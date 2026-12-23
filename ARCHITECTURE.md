# ARCHITECTURE.md — Архитектура Uroboros Robotics Runtime (`urr`)

## 1. Классификация поддоменов (Subdomains)
- **Core Domain (Ключевой поддомен — стерильный рантайм `urr::core`):**
  - Детерминированное O(1) планирование на ядре CPU, стеклесс-корутины C++26, P2996/P3394-интроспекция сообщений, Fail-Fast валидация (`AbortSignal`) и абстрактные порты (`ClockPort`, `TransportPort`, `ActuatorPort`).
- **Supporting Subdomains (Поддерживающие поддомены):**
  - `urr::watchdog` — бортовой контроль дедлайнов тиков (deadline miss detection) и перевод приводов в Safe-State.
  - `urr::shm` — zero-copy shared-memory IPC для межпроцессного обмена на одном бортовом вычислителе.
  - `urr::net` — распределенный транспорт и Ethernet-сенсоры поверх `taipan::core::IoEngine`.
- **Generic Subdomains (Общие поддомены и интеграция с семейством `taipan`):**
  - `urr::harness` — хостовый супервизор процессов симуляции (`QEMU`, `MuJoCo`) и детектор зацикливания поверх `taipan-watchdog`.
  - `urr::mcp` — адаптер поверх `taipan-mcp` и `urr::harness` для оркестрации из `taipan-harness`.
  - `apps/cli` (`urr`) — единая CLI-утилита в стиле `tpn`.

---

## 2. Ограниченные контексты (Bounded Contexts) и Единый язык (Ubiquitous Language)

| Ограниченный контекст | Namespace | Модуль (`libs/`) | Единый язык (Термины) | Границы ответственности |
| :--- | :--- | :--- | :--- | :--- |
| **Стерильный рантайм и планирование** | `urr::core` | `libs/core` | `DeterministicScheduler`, `TaskControlBlock`, `SleepHeap`, `KernelTask`, `ClockPort`, `Node`, `AbortSignal` | Чистая логика контуров (*Sense → Plan → Act*), O(1) планирование, стеклесс-корутины, P2996/P3394-валидация. Не содержит заголовков ОС. |
| **Бортовой контроль безопасности** | `urr::watchdog` | `libs/watchdog` | `DeadlineMonitor`, `ActuatorPort`, `SafetyEnvelope`, `SafeState`, `WatchdogTick` | Отслеживает пропуски дедлайнов тиков (1–10 кГц) и переводит приводы в безопасное состояние (Zero-Dependency). |
| **Локальный Zero-Copy IPC** | `urr::shm` | `libs/shm` | `ShmArena`, `RingBuffer`, `FrameSlot`, `Producer`, `Consumer`, `LatestValue` | Lock-free SPSC/MPMC кольцевые буферы в разделяемой памяти для `std::is_trivially_copyable` структур. |
| **Сетевой транспорт** | `urr::net` | `libs/net` | `TransportPort`, `NetEndpoint`, `TelemetryPacket`, `IoReactor` | Обмен данными между распределенными узлами и сенсорами поверх `taipan::io::epoll` / `IoUringEngine`. |
| **Хостовый оркестратор** | `urr::harness` | `libs/harness` | `SimSupervisor`, `ProcessGroup`, `LoopGuard`, `StuckInLoop` | Управляет жизненным циклом симуляторов (`QEMU`, `MuJoCo`), контролирует шаги и зачищает `pgid` через `taipan-watchdog`. |
| **Агентский шлюз** | `urr::mcp` | `libs/mcp` | `McpToolAdapter`, `RobotCommand`, `CognitiveSession` | Публикует P3394-аннотированные команды робота как MCP tools поверх `taipan-mcp` и `urr::harness`. |

---

## 3. Три масштаба развертывания (DDD Ports & Adapters)
Единая кодовая база `urr::core` работает в трех режимах за счет подмены адаптеров портов (`ClockPort`, `TransportPort`, `ActuatorPort`):
1. **Local / SIL-HIL (Хост-симуляция на ноутбуке):** виртуальные монотонные часы (`SimulatedClock`), in-memory lock-free кольцевые буферы, детерминированный реплей и связка с физическим симулятором под контролем `urr::harness`.
2. **Edge / Борт робота (Real-Time / Bare-Metal):** аппаратные таймеры, `io_uring` / `epoll` и `urr::shm` zero-copy IPC с изоляцией ядер CPU (CPU Pinning).
3. **Cloud / Рой:** телеметрия через `taipan::codec` / `taipan::http2_raw` и управление через `urr::mcp`.

---

## 4. Тактическая модель `urr::core` (Круг 0)
1. **Типы и порты (`urr/core/types.hpp`, `urr/core/ports.hpp` — `INTENT-001`, `INTENT-002`):**
   - `TimeNs`, `DurationNs` (арифметика строго через `std::add_sat` / `std::sub_sat`), `TaskId`, `Priority`, `AbortSignal`.
   - `concept ClockPort` (абстрактные монотонные часы + управление таймером и переключением контекста).
2. **Очередь сна (`urr/core/sleep_heap.hpp` — `INTENT-003`):**
   - `SleepHeap<MaxTasks>` — статическая бинарная min-куча на `std::array` (`O(log N)`, граница циклов `MaxTasks`).
3. **Сущность задачи и корутина (`urr/core/task.hpp` — `INTENT-004`):**
   - `TaskControlBlock` + `CoroutineStorage` (512 байт) + `KernelTask` (Zero-Alloc placement `operator new`).
4. **Агрегат планировщика (`urr/core/scheduler.hpp` — `INTENT-005`):**
   - `DeterministicScheduler<Clock, MaxTasks>` — O(1) выбор по битовой маске (`std::countr_zero`) + Round-Robin + Tickless.
5. **Lock-Free кольцо и P2996/P3394 (`urr/core/ring_buffer.hpp`, `urr/core/reflection.hpp` — `INTENT-006`, `INTENT-007`):**
   - `RingBuffer<T, Capacity>` для `std::is_trivially_copyable` структур + `consteval`-валидация аннотаций `urr::range`, `urr::unit`, `urr::qos::deadline_us`.

---

## 5. Карта контекстов (Context Map)

```text
  [ taipan-harness ] ──(MCP)──> [ urr::mcp ] ──(Supervision)──> [ urr::harness ] (taipan-watchdog)
                                      │                                │
  [ urr::net ] ──(taipan::io)────┐    │                                ▼
  [ urr::shm ] ──(Shared Mem)────┼────┼──> [ urr::core ] <──(RT)── [ urr::watchdog ]
                                 │         (ClockPort / TransportPort / ActuatorPort)
                                 ▼
                        [ Sim / Edge / Cloud ]
```
