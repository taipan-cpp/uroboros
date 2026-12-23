# AGENTS.md — Правила разработки Uroboros Robotics Runtime (`urr`)

## 1. Идентичность проекта и нейминг
- **Полное название:** **Uroboros Robotics Runtime** (аббревиатура — **`URR`**, репозиторий `taipan-cpp/uroboros`).
- **Пространства имен C++:** Корневой `namespace urr` и подпространства:
  - `urr::core` (`libs/core/include/urr/core/...`) — стерильный рантайм и микроядро (планировщик, стеклесс-корутины, `RingBuffer`, `ClockPort`, `AbortSignal`, P2996/P3394).
  - `urr::watchdog` (`libs/watchdog/include/urr/watchdog/...`) — бортовой контроль дедлайнов (1–10 кГц) и перевод приводов в Safe-State.
  - `urr::shm` (`libs/shm/include/urr/shm/...`) — zero-copy shared-memory IPC.
  - `urr::net` (`libs/net/include/urr/net/...`) — сетевой транспорт поверх `taipan::core::IoEngine`.
  - `urr::harness` (`libs/harness/include/urr/harness/...`) — хостовый оркестратор симуляторов (`QEMU`, `MuJoCo`) и детектор зацикливания поверх `taipan-watchdog`.
  - `urr::mcp` (`libs/mcp/include/urr/mcp/...`) — мост к AI-агентам поверх `taipan-mcp` и `urr::harness`.
- **Директории модулей (`libs/`):** без префикса `urr_` (`libs/core`, `libs/watchdog`, `libs/shm`, `libs/net`, `libs/harness`, `libs/mcp`).
- **Include-пути:** всегда с префиксом `urr/` (`#include "urr/core/scheduler.hpp"`).
- **CMake-таргеты и CLI:** физические таргеты `urr_*` (`urr_core`), алиасы `urr::*` (`urr::core`), макросы/C-ABI `URR_*` / `urr_*`, CLI-утилита `urr`.

## 2. Методология разработки (DDD + Intent DD + Волновой TDD)
- **Intent-Driven Development (Intent DD):** Все системные намерения, инварианты и режимы отказа фиксируются в **`INTENTS.md`**. Перед написанием кода любой сущности агент обязан свериться с её `INTENT-XXX` и реализовать проверку всех указанных там инвариантов.
- **Волновой TDD (Red -> Green -> Refactor):** Разработка внутри каждого Круга ведется строго изолированными **волнами (Waves)**:
  - **Фаза RED:** Сначала генерируется или обновляется тест (`tests/`), выражающий `INTENT-XXX` текущей волны. Тест обязан падать до реализации.
  - **Фаза GREEN:** Пишется минимальный, детерминированный код в соответствующем модуле `libs/`, достаточный для прохождения тестов волны.
  - **Фаза REFACTOR:** Код приводится к стандартам NASA Power of 10 / MISRA / CERT, устраняются предупреждения компилятора (`-Werror`) и проверяется отсутствие аллокаций на горячем пути.
- **DDD-границы (См. `ARCHITECTURE.md`):** Строго соблюдай стерильность `libs/core` и Единый язык.

## 3. Технологический стек и интеграция с семейством `taipan`
- **Стандарт и компилятор:** Pure **C++26** (`g++-16 -std=c++26 -freflection`), **CMake 3.30+**. Использование сторонних языков (кроме минимального стартового Assembly в bare-metal кругах) запрещено.
- **Декларативные сообщения (P2996 + P3394):** Вместо `.msg`/`.idl` и кодогенераторов используются обычные C++26-структуры с аннотациями (`[[=urr::range{-1.0, 1.0}]]`, `[[=urr::unit::rad_s]]`, `[[=urr::qos::deadline_us{500}]]`) и статической рефлексией P2996.
- **Переиспользование `taipan` (через `FetchContent`, строго вне `libs/core`):**
  - `taipan::codec` — сериализация телеметрии, конфигов и JSON-RPC (на горячем RT-пути используется собственный zero-copy бинарный layout).
  - `taipan::io::epoll` / `IoUringEngine` — реактор ввода-вывода для `urr::net`.
  - `taipan-watchdog` — супервизор процессов (`pgid`) и детектор `StuckInLoop` для `urr::harness`.
  - `taipan-mcp` — публикация P3394-аннотированных команд как MCP tools для `urr::mcp`.

## 4. Архитектурные инварианты и безопасность (NASA Power of 10 + MISRA / CERT / AUTOSAR)
1. **Стерильное ядро (`libs/core`):** Запрещены заголовки ОС (`<sys/*>`, `<linux/*>`, `epoll`, `io_uring`, сокеты, прямая работа с железом). Только чистая логика контуров, O(1) планировщик, стеклесс-корутины, lock-free `RingBuffer` и абстрактные порты (`ClockPort`, `TransportPort`, `ActuatorPort`).
2. **Zero-Allocation на горячем пути (1–10 кГц):** В рабочих циклах планировщика, шины и приводов запрещены динамические аллокации (`new`, `delete`, `malloc`, `std::vector`). Используются статические пулы (`std::array`, `std::inplace_vector`), интрузивные списки и размещение фреймов стеклесс-корутин внутри `TaskControlBlock`.
3. **Планировщик (Per-CPU & Partitioned SMP):** Каждое ядро CPU владеет изолированным `DeterministicScheduler` (*Share-Nothing*) с привязкой задач (**CPU Pinning**), вытеснением по приоритетам за O(1) (`std::countr_zero`) и **Round-Robin** для задач равного приоритета.
4. **Ограниченные циклы и отсутствие рекурсии (NASA #1, #2):** Запрещена прямая и косвенная рекурсия. Все циклы обязаны иметь явную верхнюю границу (`MaxTasks`, `Capacity`).
5. **Fail-Fast валидация и типобезопасность (NASA #5, MISRA, CERT):**
   - Нарушение P3394-ограничений (`NaN`, выход за `range`) немедленно активирует `AbortSignal` до вызова обработчика ноды.
   - Флаги компиляции: `-O2 -Wall -Wextra -Wpedantic -Wconversion -Wsign-conversion -Werror -fsanitize=address,undefined`.
   - Арифметика времени через `std::add_sat` / `std::sub_sat`; работа с буферами через `std::span` / `std::mdspan`; не-`void` функции помечаются `[[nodiscard]]` и возвращают `std::expected<T, Error>` или `std::optional<T>`.
