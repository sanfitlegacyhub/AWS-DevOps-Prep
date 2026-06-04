# 🚀 Embedded C++ Interview Questions
## Complete C++ Guide for Embedded Systems Engineers

---

## 📋 Table of Contents
1. [C++ Basics for Embedded](#cpp-basics-for-embedded)
2. [OOP Concepts](#oop-concepts)
3. [Memory Management](#memory-management)
4. [Templates and STL](#templates-and-stl)
5. [Modern C++ Features](#modern-cpp-features)
6. [Embedded-Specific C++](#embedded-specific-cpp)
7. [Design Patterns](#design-patterns)
8. [Performance Optimization](#performance-optimization)
9. [Real-Time Considerations](#real-time-considerations)
10. [Practical Examples](#practical-examples)

---

## 🔤 C++ BASICS FOR EMBEDDED

### Q1: What are the key differences between C and C++ for embedded systems?

**Answer:**

| Feature | C | C++ |
|---------|---|-----|
| **Paradigm** | Procedural | Multi-paradigm (OOP, Generic) |
| **Type Safety** | Weak | Strong (compile-time) |
| **Memory** | Manual | RAII, smart pointers |
| **Abstraction** | Limited | High (classes, polymorphism) |
| **Code Size** | Smaller | Potentially larger |
| **Performance** | Predictable | Can match C with optimization |

**C++ Advantages:**
```cpp
// 1. Type Safety
enum class State { IDLE, RUNNING, ERROR };
State current = State::IDLE;
// current = 5;  // ERROR - type safe

// 2. RAII (Resource Acquisition Is Initialization)
class ScopedLock {
    Mutex& m;
public:
    ScopedLock(Mutex& mutex) : m(mutex) { m.lock(); }
    ~ScopedLock() { m.unlock(); }  // Automatic cleanup
};

// 3. Templates - zero runtime overhead
template<typename T>
T max(T a, T b) { return (a > b) ? a : b; }

// 4. Namespaces
namespace Sensor {
    void init();
    int read();
}
```

**When to Use C++:**
- ✅ Complex systems needing abstraction
- ✅ Code reusability important
- ✅ Sufficient memory (>32KB RAM)
- ❌ Extremely constrained (<8KB RAM)
- ❌ Hard real-time with strict timing

---

### Q2: Explain references vs pointers in C++.

**Answer:**

| Feature | Pointer | Reference |
|---------|---------|-----------|
| **Syntax** | `int* ptr` | `int& ref` |
| **Null** | Can be NULL | Cannot be NULL |
| **Reassignment** | Can point elsewhere | Cannot rebind |
| **Initialization** | Optional | Required |
| **Arithmetic** | Allowed | Not allowed |

```cpp
// POINTERS
int x = 10;
int* ptr = &x;
ptr = nullptr;      // Can be NULL
*ptr = 20;          // Explicit dereference
ptr++;              // Arithmetic allowed

// REFERENCES
int y = 30;
int& ref = y;       // Must initialize
ref = 40;           // Implicit dereference
// ref++;           // ERROR - no arithmetic

// Function parameters
void modify_ptr(int* ptr) {
    if (ptr) *ptr = 100;  // NULL check needed
}

void modify_ref(int& ref) {
    ref = 200;  // No NULL check, cleaner
}
```

---

## 🎯 OOP CONCEPTS

### Q3: Explain the four pillars of OOP with embedded examples.

**Answer:**

### **1. ENCAPSULATION**

```cpp
class GPIO {
private:
    volatile uint32_t* port;
    uint8_t pin;
    
public:
    GPIO(uint32_t addr, uint8_t p) 
        : port((volatile uint32_t*)addr), pin(p) {}
    
    void set_high() { *port |= (1 << pin); }
    void set_low() { *port &= ~(1 << pin); }
    bool read() { return (*port & (1 << pin)) != 0; }
};

GPIO led(0x40020000, 5);
led.set_high();  // Clean interface
```

### **2. ABSTRACTION**

```cpp
class Sensor {
public:
    virtual void init() = 0;
    virtual int read() = 0;
    virtual ~Sensor() {}
};

class TemperatureSensor : public Sensor {
public:
    void init() override { /* I2C init */ }
    int read() override { /* Read temp */ return 25; }
};

void process(Sensor& s) {
    s.init();
    int value = s.read();
}
```

### **3. INHERITANCE**

```cpp
class Device {
protected:
    uint32_t base_addr;
    bool initialized;
public:
    Device(uint32_t addr) : base_addr(addr), initialized(false) {}
    virtual void init() { initialized = true; }
};

class UART : public Device {
public:
    UART(uint32_t addr) : Device(addr) {}
    void init() override {
        Device::init();
        configure_uart();
    }
    void send(uint8_t data) { /* Send */ }
};
```

### **4. POLYMORPHISM**

```cpp
class Motor {
public:
    virtual void start() = 0;
    virtual void stop() = 0;
    virtual ~Motor() {}
};

class DCMotor : public Motor {
public:
    void start() override { enable_pwm(); }
    void stop() override { disable_pwm(); }
};

class StepperMotor : public Motor {
public:
    void start() override { enable_steps(); }
    void stop() override { disable_steps(); }
};

void control(Motor& m) {
    m.start();  // Works for any motor type
}
```

---

### Q4: What is the difference between struct and class?

**Answer:**

| Feature | struct | class |
|---------|--------|-------|
| **Default Access** | public | private |
| **Use Case** | Plain data | Objects with behavior |

```cpp
// STRUCT - for data
struct Point {
    int x, y;  // public by default
};

// CLASS - for objects
class Rectangle {
    int width, height;  // private by default
public:
    Rectangle(int w, int h) : width(w), height(h) {}
    int area() const { return width * height; }
};

// Embedded use cases
struct GPIO_Registers {
    volatile uint32_t MODER;
    volatile uint32_t ODR;
    volatile uint32_t IDR;
};

struct CANMessage {
    uint32_t id;
    uint8_t data[8];
    uint8_t length;
};
```

---

### Q5: Explain constructors and destructors with RAII.

**Answer:**

```cpp
class UART {
private:
    volatile uint32_t* uart_base;
    bool is_open;
    
public:
    // Constructor
    UART(uint32_t addr) 
        : uart_base((volatile uint32_t*)addr), is_open(false) {
        init();
    }
    
    // Destructor - RAII cleanup
    ~UART() {
        if (is_open) close();
    }
    
    // Delete copy (hardware resource)
    UART(const UART&) = delete;
    UART& operator=(const UART&) = delete;
    
private:
    void init() {
        configure_uart();
        is_open = true;
    }
    
    void close() {
        disable_uart();
        is_open = false;
    }
};

// RAII Example - Automatic cleanup
class InterruptGuard {
    uint32_t saved_state;
public:
    InterruptGuard() {
        saved_state = __get_PRIMASK();
        __disable_irq();
    }
    
    ~InterruptGuard() {
        __set_PRIMASK(saved_state);
    }
};

void critical_section() {
    InterruptGuard guard;  // Interrupts disabled
    // Critical code
    if (error) return;  // Destructor still called!
}  // Interrupts restored automatically
```

---

## 💾 MEMORY MANAGEMENT

### Q6: Explain new/delete vs malloc/free.

**Answer:**

| Feature | new/delete | malloc/free |
|---------|------------|-------------|
| **Type Safety** | Yes | No (void*) |
| **Constructor** | Called | Not called |
| **Destructor** | Called | Not called |
| **Size** | Automatic | Manual |
| **Failure** | Exception | NULL |

```cpp
class Sensor {
public:
    Sensor() { printf("Constructed\n"); }
    ~Sensor() { printf("Destroyed\n"); }
};

// new/delete - calls constructor/destructor
Sensor* s1 = new Sensor();  // Constructor called
delete s1;                   // Destructor called

// malloc/free - no constructor/destructor
Sensor* s2 = (Sensor*)malloc(sizeof(Sensor));  // No constructor!
free(s2);                                       // No destructor!

// Arrays
int* arr1 = new int[10];
delete[] arr1;  // Must use delete[]

int* arr2 = (int*)malloc(10 * sizeof(int));
free(arr2);
```

**Embedded Recommendations:**

```cpp
// 1. Avoid dynamic allocation
void process() {
    static int buffer[100];  // Static, not heap
}

// 2. Use memory pools if needed
class MemoryPool {
    uint8_t pool[1024];
    bool used[10];
public:
    void* allocate(size_t size);
    void deallocate(void* ptr);
};

// 3. Placement new for pre-allocated memory
uint8_t buffer[sizeof(Sensor)];
Sensor* s = new (buffer) Sensor();  // Construct in buffer
s->~Sensor();  // Manual destructor
```

---

### Q7: What are smart pointers?

**Answer:**

```cpp
#include <memory>

// 1. unique_ptr - Single owner
void example_unique() {
    auto sensor = std::make_unique<Sensor>();
    sensor->read();
}  // Automatic cleanup

// 2. shared_ptr - Multiple owners
auto sensor = std::make_shared<Sensor>();
DataLogger logger1(sensor);  // Ref count = 2
DataLogger logger2(sensor);  // Ref count = 3
// Destroyed when all references gone

// 3. weak_ptr - Break cycles
class Node {
public:
    std::shared_ptr<Node> next;
    std::weak_ptr<Node> prev;  // Weak to avoid cycle
};
```

**Embedded Considerations:**

```cpp
// PROS:
// ✅ Automatic cleanup
// ✅ Exception safety
// ✅ Clear ownership

// CONS:
// ❌ Runtime overhead (shared_ptr)
// ❌ Code size increase
// ❌ Not deterministic

// Recommendation:
// ✅ Use unique_ptr (minimal overhead)
// ❌ Avoid shared_ptr in real-time code
```

---

## 📚 TEMPLATES AND STL

### Q8: Should STL be used in embedded systems?

**Answer:**

| Component | Suitability | Notes |
|-----------|-------------|-------|
| **array** | ✅ Good | Fixed size, no overhead |
| **vector** | ⚠️ Conditional | Dynamic, use with care |
| **list** | ❌ Avoid | Dynamic, cache unfriendly |
| **algorithm** | ✅ Good | No allocation |
| **string** | ❌ Avoid | Dynamic allocation |

```cpp
// GOOD - std::array
#include <array>
std::array<int, 10> buffer;
buffer[0] = 42;
buffer.fill(0);

// CONDITIONAL - std::vector
std::vector<int> data;
data.reserve(100);  // Pre-allocate
for (int i = 0; i < 100; i++) {
    data.push_back(i);
}

// GOOD - Algorithms
#include <algorithm>
int arr[10] = {5, 2, 8, 1, 9};
std::sort(arr, arr + 10);
auto found = std::find(arr, arr + 10, 5);

// Custom fixed-size container
template<typename T, size_t N>
class StaticVector {
    T data[N];
    size_t count;
public:
    StaticVector() : count(0) {}
    bool push_back(const T& val) {
        if (count >= N) return false;
        data[count++] = val;
        return true;
    }
    T& operator[](size_t i) { return data[i]; }
    size_t size() const { return count; }
};
```

---

## 🆕 MODERN C++ FEATURES

### Q9: What modern C++ features are useful for embedded?

**Answer:**

### **C++11:**

```cpp
// 1. auto - type deduction
auto x = 42;
auto ptr = &x;

// 2. Range-based for
int arr[] = {1, 2, 3, 4, 5};
for (auto val : arr) {
    printf("%d\n", val);
}

// 3. nullptr
int* ptr = nullptr;  // Type-safe

// 4. enum class
enum class State { IDLE, RUNNING, ERROR };
State s = State::IDLE;

// 5. constexpr
constexpr int square(int x) { return x * x; }
constexpr int result = square(5);  // Compile-time

// 6. static_assert
static_assert(sizeof(int) == 4, "int must be 4 bytes");

// 7. Lambda
auto add = [](int a, int b) { return a + b; };

// 8. Move semantics
class Buffer {
    uint8_t* data;
public:
    Buffer(Buffer&& other) noexcept {
        data = other.data;
        other.data = nullptr;
    }
};
```

### **C++14:**

```cpp
// Binary literals
uint8_t mask = 0b10101010;

// Digit separators
uint32_t large = 1'000'000;

// Generic lambdas
auto add = [](auto a, auto b) { return a + b; };
```

### **C++17:**

```cpp
// if with initializer
if (auto result = calculate(); result > 0) {
    // use result
}

// Structured bindings
auto [x, y] = get_coordinates();

// constexpr if
template<typename T>
void process(T value) {
    if constexpr (std::is_integral_v<T>) {
        // Integer processing
    }
}
```

---

## ⚡ EMBEDDED-SPECIFIC C++

### Q10: How to interface with hardware registers?

**Answer:**

**Method 1: Structure Mapping**

```cpp
struct GPIO_Registers {
    volatile uint32_t MODER;
    volatile uint32_t ODR;
    volatile uint32_t IDR;
};

#define GPIOA ((GPIO_Registers*)0x40020000)

GPIOA->MODER |= (1 << 10);
GPIOA->ODR |= (1 << 5);
```

**Method 2: C++ Class Wrapper**

```cpp
class GPIO {
    volatile uint32_t* base;
    uint8_t pin;
public:
    enum class Mode { INPUT, OUTPUT, ALTERNATE, ANALOG };
    
    GPIO(uint32_t addr, uint8_t p) 
        : base((volatile uint32_t*)addr), pin(p) {}
    
    void set_mode(Mode m) {
        volatile uint32_t* moder = base;
        *moder &= ~(0x3 << (pin * 2));
        *moder |= (static_cast<uint32_t>(m) << (pin * 2));
    }
    
    void set_high() {
        *(base + 5) |= (1 << pin);
    }
    
    void set_low() {
        *(base + 5) &= ~(1 << pin);
    }
};

GPIO led(0x40020000, 5);
led.set_mode(GPIO::Mode::OUTPUT);
led.set_high();
```

**Method 3: Template-Based (Zero Overhead)**

```cpp
template<uint32_t BASE, uint8_t PIN>
class GPIOPin {
    static constexpr volatile uint32_t* ODR = 
        (volatile uint32_t*)(BASE + 0x14);
public:
    static void set_high() {
        *ODR |= (1 << PIN);
    }
    
    static void set_low() {
        *ODR &= ~(1 << PIN);
    }
};

using LED = GPIOPin<0x40020000, 5>;
LED::set_high();  // Single instruction
```

---

## 🎨 DESIGN PATTERNS

### Q11: Common design patterns for embedded systems.

**Answer:**

### **1. Singleton**

```cpp
class UART {
    static UART* instance;
    UART() { /* Init */ }
    UART(const UART&) = delete;
public:
    static UART& get() {
        if (!instance) instance = new UART();
        return *instance;
    }
    void send(uint8_t data) { /* Send */ }
};

UART::get().send(0x42);
```

### **2. Observer**

```cpp
class Observer {
public:
    virtual void update(int data) = 0;
    virtual ~Observer() {}
};

class Subject {
    Observer* observers[10];
    int count;
public:
    void attach(Observer* o) { observers[count++] = o; }
    void notify(int data) {
        for (int i = 0; i < count; i++)
            observers[i]->update(data);
    }
};
```

### **3. State Machine**

```cpp
class State {
public:
    virtual void handle() = 0;
    virtual ~State() {}
};

class IdleState : public State {
    void handle() override { /* Idle */ }
};

class StateMachine {
    State* current;
public:
    void set_state(State* s) { current = s; }
    void execute() { current->handle(); }
};
```

---

## ⚡ PERFORMANCE OPTIMIZATION

### Q12: How to optimize C++ for embedded?

**Answer:**

```cpp
// 1. Inline small functions
inline int max(int a, int b) {
    return (a > b) ? a : b;
}

// 2. constexpr for compile-time
constexpr int square(int x) { return x * x; }

// 3. Avoid virtual in critical paths
template<typename T>
void process(T& obj) {
    obj.process();  // No vtable lookup
}

// 4. Use const for ROM placement
const uint8_t lookup[256] = { /* data */ };

// 5. Minimize dynamic allocation
static int buffer[100];  // Not heap

// 6. Use references
void process(int& ref) {
    ref = 42;  // No null check
}

// 7. Cache loop conditions
int len = strlen(str);
for (int i = 0; i < len; i++) { }

// 8. Bit fields for memory
struct Config {
    uint32_t enable : 1;
    uint32_t interrupt : 1;
    uint32_t reserved : 30;
};
```

---

## ⏱️ REAL-TIME CONSIDERATIONS

### Q13: Real-time C++ considerations.

**Answer:**

```cpp
// 1. Disable exceptions
// Compiler flag: -fno-exceptions

// Use error codes instead
enum class Error { OK, TIMEOUT, INVALID };

Error operation() {
    if (error) return Error::TIMEOUT;
    return Error::OK;
}

// 2. Disable RTTI
// Compiler flag: -fno-rtti

// 3. Avoid dynamic allocation
class Task {
    static int buffer[100];  // Pre-allocated
public:
    void execute() { /* Use buffer */ }
};

// 4. Interrupt-safe code
volatile bool flag = false;

void ISR() {
    flag = true;
}

// Atomic operations
#include <atomic>
std::atomic<int> counter(0);

void ISR() {
    counter.fetch_add(1);
}

// 5. Critical sections
class CriticalSection {
public:
    CriticalSection() { __disable_irq(); }
    ~CriticalSection() { __enable_irq(); }
};

void update() {
    CriticalSection cs;
    shared_data = value;
}
```

---

## 💻 PRACTICAL EXAMPLES

### Q14: Implement a circular buffer.

**Answer:**

```cpp
template<typename T, size_t SIZE>
class CircularBuffer {
    T buffer[SIZE];
    size_t head, tail, count;
    
public:
    CircularBuffer() : head(0), tail(0), count(0) {}
    
    bool push(const T& item) {
        if (is_full()) return false;
        buffer[head] = item;
        head = (head + 1) % SIZE;
        count++;
        return true;
    }
    
    bool pop(T& item) {
        if (is_empty()) return false;
        item = buffer[tail];
        tail = (tail + 1) % SIZE;
        count--;
        return true;
    }
    
    bool is_empty() const { return count == 0; }
    bool is_full() const { return count == SIZE; }
    size_t size() const { return count; }
    void clear() { head = tail = count = 0; }
};

// Usage
CircularBuffer<uint8_t, 16> uart_rx;

void UART_IRQ() {
    uint8_t data = UART->DR;
    uart_rx.push(data);
}

void process() {
    uint8_t data;
    while (uart_rx.pop(data)) {
        handle(data);
    }
}
```

---

### Q15: Implement a hardware timer wrapper.

**Answer:**

```cpp
class Timer {
    volatile uint32_t* base;
    uint32_t frequency;
    
public:
    Timer(uint32_t addr, uint32_t freq) 
        : base((volatile uint32_t*)addr), frequency(freq) {}
    
    void start() {
        *(base + 0) |= 0x01;  // Enable
    }
    
    void stop() {
        *(base + 0) &= ~0x01;  // Disable
    }
    
    void set_period(uint32_t ms) {
        uint32_t ticks = (frequency * ms) / 1000;
        *(base + 1) = ticks;
    }
    
    bool is_expired() {
        return (*(base + 2) & 0x01) != 0;
    }
    
    void clear_flag() {
        *(base + 2) &= ~0x01;
    }
};

// Usage
Timer timer1(0x40000000, 72000000);
timer1.set_period(1000);  // 1 second
timer1.start();

while (!timer1.is_expired()) {
    // Wait
}
timer1.clear_flag();
```

---

## 📚 Summary

This guide covers **15 essential C++ topics** for embedded systems:

✅ C++ vs C differences
✅ OOP principles (Encapsulation, Abstraction, Inheritance, Polymorphism)
✅ Memory management (new/delete, smart pointers)
✅ Templates and STL usage
✅ Modern C++ features (C++11/14/17)
✅ Hardware interfacing techniques
✅ Design patterns (Singleton, Observer, State)
✅ Performance optimization
✅ Real-time considerations
✅ Practical implementations

**Key Takeaways:**
- Use C++ features that provide zero-cost abstraction
- Avoid exceptions and RTTI in real-time code
- Prefer static allocation over dynamic
- Use templates for compile-time polymorphism
- Apply RAII for automatic resource management
- Choose appropriate STL containers (array, algorithm)
- Leverage modern C++ for type safety and clarity

**Study these concepts to excel in embedded C++ interviews!**