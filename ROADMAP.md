# ROADMAP.md — План разработки Uroboros Robotics Runtime (`urr`)

## Круг 0: Стерильный рантайм `urr::core` (Local / SIL Simulation — Pure C++26)
*На этом этапе проект полностью автономный (Zero-Dependency), внешние пакеты семейства `taipan` не требуются.*

### Волна 0.1: Контракт времени, `ClockPort` и базовое вытеснение O(1)
- **Intent-ссылки:** `INTENT-001`, `INTENT-002`, `INTENT-005`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_1_preemption_and_pool_limits()` — проверка защищенной арифметики времени (`std::add_sat`), отказа при исчерпании пула `MaxTasks` и вытеснения `Telemetry` (prio 20) задачей `MotorControl` (prio 1).
  - *Green:* Реализация `libs/core/include/urr/core/types.hpp`, `ports.hpp` (`ClockPort`, `SimulatedClock`) и базового `DeterministicScheduler` с O(1) битовой маской.
  - *Refactor:* Проверка стерильности `libs/core` (отсутствие заголовков ОС) и сборка с `-Wconversion -Werror`.

### Волна 0.2: Справедливость внутри приоритета (Round-Robin) и O(log N) сон
- **Intent-ссылки:** `INTENT-003`, `INTENT-005`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_2_round_robin_and_sleep_heap()` — переключение между `WorkerA` и `WorkerB` (оба prio 10, квант `2_ms`) и пробуждение спящих задач из `SleepHeap<MaxTasks>`.
  - *Green:* Реализация `libs/core/include/urr/core/sleep_heap.hpp` и учета `remaining_slice` в `DeterministicScheduler`.
  - *Refactor:* Аудит циклов `SleepHeap` на жесткую границу `MaxTasks` (NASA Rule #2).

### Волна 0.3: Асинхронное исполнение без стеков (Zero-Alloc Coroutines)
- **Intent-ссылки:** `INTENT-004`, `INTENT-005`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_3_stackless_coroutines_zero_alloc()` — многократная приостановка `KernelTask` через `co_await sched.sleep_for(...)` внутри статического `CoroutineStorage` (512 байт) в `TaskControlBlock` и освобождение слота при завершении.
  - *Green:* Реализация `libs/core/include/urr/core/task.hpp` и `SleepAwaiter`.
  - *Refactor:* Проверка под ASan/UBSan отсутствия утечек и выхода за границы буфера фрейма.

### Волна 0.4: Устойчивость к гонкам (Deterministic Preemption Fuzzing)
- **Intent-ссылки:** `INTENT-005`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_4_preemption_fuzzing()` — детерминированный фаззер на 100 000 виртуальных тактов с псевдослучайной генерацией длительностей сна и прерываний.
  - *Green:* Устранение граничных дефектов Tickless-таймера и состояний TCB.
  - *Refactor:* Проверка соответствия `ready_bitmap_` и списков `Ready` на каждом такте.

### Волна 0.5: Zero-Copy транспорт рантайма (`urr::core::RingBuffer`)
- **Intent-ссылки:** `INTENT-006`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_5_ring_buffer_latest_value_tsan()` — многопоточный стресс-тест `Producer -> Consumer` под `-fsanitize=thread` с политикой *Latest-Value*.
  - *Green:* Реализация `libs/core/include/urr/core/ring_buffer.hpp` для `std::is_trivially_copyable` структур с выравниванием `alignas(64)`.
  - *Refactor:* Устранение *False Sharing* и проверка нулевых аллокаций.

### Волна 0.6: Рефлексия P2996, аннотации P3394 и Fail-Fast валидация
- **Intent-ссылки:** `INTENT-007`.
- **TDD-цикл:**
  - *Red:* `test_wave_0_6_p2996_p3394_fail_fast_validation()` — проверка `[[=urr::range{-1.0, 1.0}]]`, обнаружения `NaN` и активации `AbortSignal` до вызова ноды.
  - *Green:* Реализация `libs/core/include/urr/core/reflection.hpp` (`g++-16 -freflection`) и типизированного `Node` / pub-sub.
  - *Refactor:* Вывод бинарного layout и схемы интроспекции в `consteval`.

---

## Круг 1: Аппаратный фундамент и `urr::watchdog` (Bare-Metal SMP / Edge)
- **Волна 1.1:** Кросс-компиляция `urr_core` (`-ffreestanding -fno-exceptions -fno-rtti`), загрузка через Limine, UART и перехват `AbortSignal` в `kernel_panic()`.
- **Волна 1.2:** Реализация `BareMetalClock` (`ClockPort`) поверх аппаратного таймера (APIC / ARM Generic Timer) в режиме Tickless + ассемблерный `switch_context` + SMP **CPU Pinning**.
- **Волна 1.3:** Модуль `libs/watchdog` (`urr::watchdog`) — бортовой детектор пропуска дедлайнов (`urr::qos::deadline_us`) и перевод `ActuatorPort` в Safe-State.

## Круг 2: Изоляция, Shared-Memory IPC (`urr::shm`) и Capabilities
- **Волна 2.1:** Переключение в User-space (Ring 3 / EL0) и аппаратная изоляция адресных пространств.
- **Волна 2.2:** Модуль `libs/shm` (`urr::shm`) — zero-copy транспорт через разделяемую память для межпроцессного обмена на одном бортовом вычислителе.
- **Волна 2.3:** Система объектных прав (*Capabilities*) для разграничения доступа к `ActuatorPort` и DMA-страницам.

## Круг 3: Сетевой слой (`urr::net`), оркестратор (`urr::harness`), агентский шлюз (`urr::mcp`) и CLI (`urr`)
*Подготовка к Кругу 3: выделение `taipan-mcp` и `taipan-watchdog` из `taipan-harness` в самостоятельные репозитории / CMake-пакеты.*
- **Волна 3.1:** Модуль `libs/net` (`urr::net`) поверх `taipan::io::epoll` / `IoUringEngine` + телеметрия через `taipan::codec`.
- **Волна 3.2:** Модуль `libs/harness` (`urr::harness`, `INTENT-008`) — супервизор процессов симуляторов (`QEMU`, `MuJoCo`) и детектор зацикливания (`StuckInLoop`, `kill(-pgid)`) поверх выделенного `taipan-watchdog`.
- **Волна 3.3:** Модуль `libs/mcp` (`urr::mcp`, `INTENT-008`) поверх выделенного `taipan-mcp` и `urr::harness` для безопасного управления роботом из `taipan-harness`.
- **Волна 3.4:** Утилита `apps/cli` (`urr run`, `urr topic echo`, `urr graph`).

## Круг 4: Цифровой двойник (Sim-to-Real-to-Sim на ноутбуке)
- **Волна 4.1:** Мост `QEMU (ivshmem / UART) <-> MuJoCo / Gazebo` на хосте под управлением `urr::harness`.
- **Волна 4.2:** Замкнутый контур *Sense → Plan → Act* виртуального робота (1–4 кГц) и детерминированный реплей черного ящика (Flight Recorder).
