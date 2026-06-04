# 🎯 Basic Embedded C & OS Interview Questions
## With Detailed Explanations for 2.5 Years Experience

---

## 📋 Table of Contents
1. [C Programming Basics](#c-programming-basics)
2. [Pointers Fundamentals](#pointers-fundamentals)
3. [Memory Concepts](#memory-concepts)
4. [Embedded C Basics](#embedded-c-basics)
5. [Microcontroller Basics](#microcontroller-basics)
6. [Basic OS Concepts](#basic-os-concepts)
7. [Communication Basics](#communication-basics)
8. [Debugging Basics](#debugging-basics)

---

## 💻 C PROGRAMMING BASICS

### Q1: What is the difference between `int` and `unsigned int`?

**Simple Answer:**
- `int` can store both positive and negative numbers
- `unsigned int` can only store positive numbers (0 and above)

**Detailed Explanation:**

```c
#include <stdio.h>
#include <limits.h>

int main() {
    // int (signed integer)
    int signed_num = -100;        // Can be negative
    printf("int range: %d to %d\n", INT_MIN, INT_MAX);
    // Output: -2147483648 to 2147483647 (on 32-bit system)
    
    // unsigned int
    unsigned int unsigned_num = 100;  // Only positive
    printf("unsigned int range: 0 to %u\n", UINT_MAX);
    // Output: 0 to 4294967295 (on 32-bit system)
    
    // What happens with negative assignment?
    unsigned int test = -1;
    printf("unsigned int = -1 gives: %u\n", test);
    // Output: 4294967295 (wraps around!)
    
    return 0;
}
```

**When to use which:**
```c
// Use int when:
int temperature = -10;        // Can be negative
int balance = -500;           // Can be negative

// Use unsigned int when:
unsigned int age = 25;        // Never negative
unsigned int count = 0;       // Counter (never negative)
unsigned int array_size = 10; // Size (never negative)
```

**Common Interview Follow-up:**
"What happens if you store -1 in unsigned int?"
```c
unsigned int x = -1;
// Result: 4294967295 (maximum value)
// Why? Two's complement representation wraps around
```

---

### Q2: What is the difference between `++i` and `i++`?

**Simple Answer:**
- `++i` (pre-increment): Increment first, then use the value
- `i++` (post-increment): Use the value first, then increment

**Detailed Explanation:**

```c
#include <stdio.h>

int main() {
    int i, j, result;
    
    // Pre-increment (++i)
    i = 5;
    result = ++i;  // i becomes 6 first, then assigned to result
    printf("Pre-increment: i = %d, result = %d\n", i, result);
    // Output: i = 6, result = 6
    
    // Post-increment (i++)
    j = 5;
    result = j++;  // j's current value (5) assigned to result, then j becomes 6
    printf("Post-increment: j = %d, result = %d\n", j, result);
    // Output: j = 6, result = 5
    
    return 0;
}
```

**Step-by-Step Example:**

```c
// Pre-increment (++i)
int i = 10;
int x = ++i;
// Step 1: i = i + 1  (i becomes 11)
// Step 2: x = i      (x gets 11)
// Result: i = 11, x = 11

// Post-increment (i++)
int j = 10;
int y = j++;
// Step 1: y = j      (y gets 10)
// Step 2: j = j + 1  (j becomes 11)
// Result: j = 11, y = 10
```

**In Loops:**
```c
// Both work the same in simple loops
for (int i = 0; i < 10; i++) {   // Post-increment
    printf("%d ", i);
}

for (int i = 0; i < 10; ++i) {   // Pre-increment
    printf("%d ", i);
}
// Both print: 0 1 2 3 4 5 6 7 8 9

// But different in complex expressions
int arr[5] = {1, 2, 3, 4, 5};
int i = 0;
int value1 = arr[i++];  // value1 = arr[0], then i = 1
int value2 = arr[++i];  // i = 2, then value2 = arr[2]
```

**Performance Note:**
```c
// For simple types (int, char), no difference
// For complex types (objects in C++), ++i is slightly faster
// In embedded systems, compiler usually optimizes both the same way
```

---

### Q3: What is the difference between `#define` and `const`?

**Simple Answer:**
- `#define` is a preprocessor directive (text replacement before compilation)
- `const` is a constant variable (has type and memory location)

**Detailed Explanation:**

```c
#include <stdio.h>

// #define - Preprocessor directive
#define MAX_SIZE 100
#define PI 3.14159
#define SQUARE(x) ((x) * (x))

// const - Constant variable
const int max_size = 100;
const float pi = 3.14159;

int main() {
    // 1. Type Safety
    #define VALUE 10
    const int value = 10;
    
    // #define has no type
    int x = VALUE;      // OK
    float y = VALUE;    // OK (no type checking)
    
    // const has type
    int a = value;      // OK
    // float b = value; // Warning: implicit conversion
    
    // 2. Scope
    #define GLOBAL 5    // Always global scope
    {
        const int local = 5;  // Can have block scope
        printf("%d\n", local);
    }
    // printf("%d\n", local);  // Error: out of scope
    
    // 3. Debugging
    #define DEBUG_VAL 42
    const int debug_val = 42;
    
    // In debugger:
    // DEBUG_VAL - Not visible (replaced before compilation)
    // debug_val - Visible with value
    
    // 4. Memory
    #define NO_MEMORY 100  // No memory allocated
    const int has_memory = 100;  // Memory allocated
    
    // 5. Pointer
    // Can't take address of #define
    // int *ptr = &MAX_SIZE;  // Error!
    
    // Can take address of const
    const int *ptr = &max_size;  // OK
    printf("Address: %p\n", (void*)ptr);
    
    return 0;
}
```

**Macro Pitfalls:**

```c
// Problem 1: No type checking
#define VALUE 10
float x = VALUE;  // No warning, but might not be intended

// Problem 2: Multiple evaluation
#define SQUARE(x) x * x
int result = SQUARE(2 + 3);
// Expands to: 2 + 3 * 2 + 3 = 2 + 6 + 3 = 11 (Wrong!)
// Expected: (2 + 3) * (2 + 3) = 25

// Solution: Use parentheses
#define SQUARE_SAFE(x) ((x) * (x))
int result2 = SQUARE_SAFE(2 + 3);  // Correct: 25

// Problem 3: Side effects
int i = 5;
int result3 = SQUARE_SAFE(i++);
// Expands to: ((i++) * (i++))
// i gets incremented twice! Undefined behavior!
```

**When to Use Which:**

```c
// Use #define for:
#define MAX_BUFFER_SIZE 1024    // Configuration constants
#define LED_PIN 13              // Hardware pin numbers
#define ENABLE_DEBUG            // Conditional compilation

#ifdef ENABLE_DEBUG
    printf("Debug mode\n");
#endif

// Use const for:
const float PI = 3.14159;       // Mathematical constants
const int array_size = 10;      // Array sizes
const char* message = "Hello";  // String constants

// In embedded systems:
#define UART_BASE_ADDR 0x40013800  // Hardware addresses (no memory needed)
const uint32_t timeout_ms = 1000;  // Timeout values (type-safe)
```

---

### Q4: What is the difference between `struct` and `union`?

**Simple Answer:**
- `struct`: All members have their own memory space
- `union`: All members share the same memory space

**Detailed Explanation:**

```c
#include <stdio.h>

// Structure - Each member has separate memory
struct Student {
    int id;        // 4 bytes
    char grade;    // 1 byte
    float marks;   // 4 bytes
};  // Total: 12 bytes (with padding)

// Union - All members share same memory
union Data {
    int i;         // 4 bytes
    char c;        // 1 byte
    float f;       // 4 bytes
};  // Total: 4 bytes (size of largest member)

int main() {
    // Structure example
    struct Student s1;
    s1.id = 101;
    s1.grade = 'A';
    s1.marks = 95.5;
    
    printf("Structure:\n");
    printf("ID: %d\n", s1.id);        // 101
    printf("Grade: %c\n", s1.grade);  // A
    printf("Marks: %.1f\n", s1.marks);// 95.5
    printf("Size: %zu bytes\n\n", sizeof(s1));  // 12 bytes
    
    // Union example
    union Data d1;
    d1.i = 10;
    printf("Union:\n");
    printf("After d1.i = 10:\n");
    printf("i: %d\n", d1.i);  // 10
    printf("c: %c\n", d1.c);  // Garbage (shares memory with i)
    printf("f: %f\n", d1.f);  // Garbage (shares memory with i)
    
    d1.c = 'A';
    printf("\nAfter d1.c = 'A':\n");
    printf("i: %d\n", d1.i);  // Changed! (shares memory)
    printf("c: %c\n", d1.c);  // A
    printf("f: %f\n", d1.f);  // Garbage
    
    printf("Size: %zu bytes\n", sizeof(d1));  // 4 bytes
    
    return 0;
}
```

**Memory Layout:**

```
Structure Memory Layout:
+--------+--------+--------+--------+
|   id   |   id   |   id   |   id   |  (4 bytes)
+--------+--------+--------+--------+
| grade  | padding| padding| padding|  (1 byte + 3 padding)
+--------+--------+--------+--------+
| marks  | marks  | marks  | marks  |  (4 bytes)
+--------+--------+--------+--------+
Total: 12 bytes

Union Memory Layout:
+--------+--------+--------+--------+
|    Shared Memory Space (4 bytes) |
|  i  OR  c  OR  f                 |
+--------+--------+--------+--------+
Total: 4 bytes (size of largest member)
```

**Practical Use Cases:**

```c
// Use Case 1: Type Conversion
union FloatBytes {
    float f;
    uint8_t bytes[4];
};

void print_float_bytes(float value) {
    union FloatBytes fb;
    fb.f = value;
    
    printf("Float %.2f as bytes: ", fb.f);
    for (int i = 0; i < 4; i++) {
        printf("%02X ", fb.bytes[i]);
    }
    printf("\n");
}

// Use Case 2: Memory-Efficient Data Storage
union SensorData {
    int temperature;    // When reading temperature
    int pressure;       // When reading pressure
    int humidity;       // When reading humidity
};  // Only one sensor value at a time, saves memory

// Use Case 3: Bit Manipulation
union Register {
    uint32_t full_register;
    struct {
        uint8_t byte0;
        uint8_t byte1;
        uint8_t byte2;
        uint8_t byte3;
    } bytes;
};

void access_register_bytes(void) {
    union Register reg;
    reg.full_register = 0x12345678;
    
    printf("Full: 0x%08X\n", reg.full_register);
    printf("Byte 0: 0x%02X\n", reg.bytes.byte0);  // 0x78
    printf("Byte 1: 0x%02X\n", reg.bytes.byte1);  // 0x56
}

// Use Case 4: Protocol Parsing
union PacketData {
    uint8_t raw_bytes[64];
    struct {
        uint8_t header;
        uint8_t command;
        uint16_t length;
        uint8_t payload[60];
    } packet;
};
```

**Common Interview Question:**
"Can you access all union members simultaneously?"

```c
union Test {
    int i;
    char c;
};

union Test t;
t.i = 65;  // Binary: 00000000 00000000 00000000 01000001

printf("i = %d\n", t.i);  // 65
printf("c = %c\n", t.c);  // 'A' (ASCII 65)
// Both share memory, so c gets the lowest byte of i
```

---

## 🎯 POINTERS FUNDAMENTALS

### Q5: What is a pointer? Why do we use pointers?

**Simple Answer:**
A pointer is a variable that stores the memory address of another variable.

**Detailed Explanation:**

```c
#include <stdio.h>

int main() {
    // Regular variable
    int num = 10;
    
    // Pointer variable (stores address)
    int *ptr = &num;  // & = address-of operator
    
    printf("Value of num: %d\n", num);           // 10
    printf("Address of num: %p\n", (void*)&num); // e.g., 0x7ffd5c
    printf("Value of ptr: %p\n", (void*)ptr);    // Same as &num
    printf("Value at ptr: %d\n", *ptr);          // 10 (* = dereference)
    
    // Modify through pointer
    *ptr = 20;
    printf("New value of num: %d\n", num);       // 20
    
    return 0;
}
```

**Visual Representation:**

```
Memory Layout:
Address    Variable    Value
0x1000     num         10
0x2000     ptr         0x1000  (points to num)

After *ptr = 20:
Address    Variable    Value
0x1000     num         20      (changed!)
0x2000     ptr         0x1000  (still points to num)
```

**Why Use Pointers?**

**1. Pass by Reference (Modify Function Arguments)**

```c
// Without pointer (pass by value) - DOESN'T WORK
void increment_wrong(int x) {
    x = x + 1;  // Only modifies local copy
}

// With pointer (pass by reference) - WORKS
void increment_correct(int *x) {
    *x = *x + 1;  // Modifies original variable
}

int main() {
    int num = 10;
    
    increment_wrong(num);
    printf("After wrong: %d\n", num);  // Still 10
    
    increment_correct(&num);
    printf("After correct: %d\n", num);  // Now 11
    
    return 0;
}
```

**2. Dynamic Memory Allocation**

```c
#include <stdlib.h>

int main() {
    // Allocate memory at runtime
    int *arr = (int*)malloc(5 * sizeof(int));
    
    if (arr == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }
    
    // Use the allocated memory
    for (int i = 0; i < 5; i++) {
        arr[i] = i * 10;
    }
    
    // Print values
    for (int i = 0; i < 5; i++) {
        printf("%d ", arr[i]);  // 0 10 20 30 40
    }
    
    // Free memory
    free(arr);
    arr = NULL;  // Good practice
    
    return 0;
}
```

**3. Arrays and Strings**

```c
int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    int *ptr = arr;  // Array name is a pointer to first element
    
    // Access array elements using pointer
    printf("First element: %d\n", *ptr);      // 1
    printf("Second element: %d\n", *(ptr+1)); // 2
    printf("Third element: %d\n", ptr[2]);    // 3
    
    // String is array of characters
    char *str = "Hello";
    printf("String: %s\n", str);
    printf("First char: %c\n", *str);         // H
    printf("Second char: %c\n", *(str+1));    // e
    
    return 0;
}
```

**4. Function Pointers (Callbacks)**

```c
// Function pointer for callbacks
void process_data(int data, void (*callback)(int)) {
    // Do some processing
    int result = data * 2;
    
    // Call the callback function
    callback(result);
}

void print_result(int value) {
    printf("Result: %d\n", value);
}

int main() {
    process_data(5, print_result);  // Output: Result: 10
    return 0;
}
```

**5. Linked Data Structures**

```c
// Node in linked list
struct Node {
    int data;
    struct Node *next;  // Pointer to next node
};

int main() {
    // Create nodes
    struct Node node1 = {10, NULL};
    struct Node node2 = {20, NULL};
    struct Node node3 = {30, NULL};
    
    // Link nodes
    node1.next = &node2;
    node2.next = &node3;
    
    // Traverse list
    struct Node *current = &node1;
    while (current != NULL) {
        printf("%d -> ", current->data);
        current = current->next;
    }
    printf("NULL\n");  // Output: 10 -> 20 -> 30 -> NULL
    
    return 0;
}
```

**Common Pointer Mistakes:**

```c
// Mistake 1: Uninitialized pointer
int *ptr;  // Wild pointer - points to random memory
*ptr = 10;  // CRASH! Undefined behavior

// Correct:
int *ptr = NULL;  // Initialize to NULL
if (ptr != NULL) {
    *ptr = 10;
}

// Mistake 2: Dangling pointer
int *ptr = (int*)malloc(sizeof(int));
free(ptr);
*ptr = 10;  // CRASH! Accessing freed memory

// Correct:
free(ptr);
ptr = NULL;  // Set to NULL after free

// Mistake 3: Memory leak
void function() {
    int *ptr = (int*)malloc(sizeof(int));
    // Forgot to free!
}  // Memory leaked

// Correct:
void function() {
    int *ptr = (int*)malloc(sizeof(int));
    // Use ptr
    free(ptr);
}
```

---

### Q6: What is NULL pointer? What is void pointer?

**Simple Answer:**
- **NULL pointer**: Pointer that points to nothing (address 0)
- **void pointer**: Generic pointer that can point to any data type

**Detailed Explanation:**

**NULL Pointer:**

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    // NULL pointer - points to nothing
    int *ptr = NULL;
    
    // Always check before dereferencing
    if (ptr == NULL) {
        printf("Pointer is NULL\n");
    }
    
    // Safe to use
    if (ptr != NULL) {
        *ptr = 10;  // This won't execute
    }
    
    // Common use: Check malloc success
    int *arr = (int*)malloc(10 * sizeof(int));
    if (arr == NULL) {
        printf("Memory allocation failed\n");
        return 1;
    }
    
    // Use arr...
    
    free(arr);
    arr = NULL;  // Good practice: set to NULL after free
    
    return 0;
}
```

**void Pointer (Generic Pointer):**

```c
#include <stdio.h>

int main() {
    int i = 10;
    float f = 3.14;
    char c = 'A';
    
    // void pointer can point to any type
    void *ptr;
    
    // Point to int
    ptr = &i;
    printf("int value: %d\n", *(int*)ptr);  // Must cast before use
    
    // Point to float
    ptr = &f;
    printf("float value: %.2f\n", *(float*)ptr);
    
    // Point to char
    ptr = &c;
    printf("char value: %c\n", *(char*)ptr);
    
    return 0;
}
```

**Practical Uses:**

```c
// Use Case 1: Generic functions (like malloc)
void* malloc(size_t size);  // Returns void* (can be any type)

int *int_ptr = (int*)malloc(sizeof(int));
float *float_ptr = (float*)malloc(sizeof(float));

// Use Case 2: Generic data structures
typedef struct {
    void *data;  // Can store any type
    size_t size;
} GenericContainer;

void store_int(GenericContainer *container, int value) {
    container->data = malloc(sizeof(int));
    *(int*)(container->data) = value;
    container->size = sizeof(int);
}

void store_float(GenericContainer *container, float value) {
    container->data = malloc(sizeof(float));
    *(float*)(container->data) = value;
    container->size = sizeof(float);
}

// Use Case 3: Callback functions with generic data
void process_data(void *data, void (*callback)(void*)) {
    // Process data
    callback(data);
}

void print_int(void *data) {
    printf("Value: %d\n", *(int*)data);
}

int main() {
    int value = 42;
    process_data(&value, print_int);
    return 0;
}
```

**Important Rules:**

```c
// 1. Cannot dereference void pointer directly
void *ptr = &some_variable;
// *ptr = 10;  // ERROR! Must cast first
*(int*)ptr = 10;  // OK

// 2. Cannot do pointer arithmetic on void pointer
void *ptr = &some_variable;
// ptr++;  // ERROR! Compiler doesn't know size
int *int_ptr = (int*)ptr;
int_ptr++;  // OK

// 3. Can compare void pointers
void *ptr1 = &var1;
void *ptr2 = &var2;
if (ptr1 == ptr2) {  // OK
    printf("Same address\n");
}
```

---

## 💾 MEMORY CONCEPTS

### Q7: What are different memory segments in C?

**Simple Answer:**
C programs use different memory areas:
1. **Text/Code** - Program instructions
2. **Data** - Initialized global/static variables
3. **BSS** - Uninitialized global/static variables
4. **Heap** - Dynamic memory (malloc)
5. **Stack** - Local variables, function calls

**Detailed Explanation:**

```c
#include <stdio.h>
#include <stdlib.h>

// 1. TEXT SEGMENT (Code)
void function() {
    // Function code stored here
}

// 2. DATA SEGMENT (Initialized global/static)
int global_initialized = 10;
static int static_initialized = 20;

// 3. BSS SEGMENT (Uninitialized global/static)
int global_uninitialized;
static int static_uninitialized;

int main() {
    // 5. STACK (Local variables)
    int local_var = 30;
    char local_array[10];
    
    // 4. HEAP (Dynamic memory)
    int *heap_var = (int*)malloc(sizeof(int));
    *heap_var = 40;
    
    printf("Addresses:\n");
    printf("Code (function):     %p\n", (void*)function);
    printf("Data (global init):  %p\n", (void*)&global_initialized);
    printf("BSS (global uninit): %p\n", (void*)&global_uninitialized);
    printf("Stack (local):       %p\n", (void*)&local_var);
    printf("Heap (malloc):       %p\n", (void*)heap_var);
    
    free(heap_var);
    return 0;
}
```

**Memory Layout:**

```
High Address
┌─────────────────────┐
│   Command Line      │
│   Arguments & Env   │
├─────────────────────┤
│       STACK         │  ← Grows downward
│   (Local variables) │
│   (Function calls)  │
│         ↓           │
├─────────────────────┤
│         ↑           │
│       HEAP          │  ← Grows upward
│  (Dynamic memory)   │
│     malloc/free     │
├─────────────────────┤
│        BSS          │
│   (Uninitialized    │
│    global/static)   │
├─────────────────────┤
│       DATA          │
│    (Initialized     │
│    global/static)   │
├─────────────────────┤
│    TEXT/CODE        │
│  (Program code)     │
│    (Read-only)      │
└─────────────────────┘
Low Address
```

**Detailed Examples:**

```c
#include <stdio.h>
#include <stdlib.h>

// DATA segment
int data_var = 100;              // Initialized global
static int static_data = 200;    // Initialized static

// BSS segment
int bss_var;                     // Uninitialized global
static int static_bss;           // Uninitialized static

void demonstrate_stack() {
    // STACK segment
    int stack_var1 = 10;         // Local variable
    int stack_var2 = 20;
    char stack_array[100];
    
    printf("\nStack variables:\n");
    printf("stack_var1: %p\n", (void*)&stack_var1);
    printf("stack_var2: %p\n", (void*)&stack_var2);
    printf("Difference: %ld bytes\n", 
           (char*)&stack_var1 - (char*)&stack_var2);
}

void demonstrate_heap() {
    // HEAP segment
    int *heap1 = (int*)malloc(sizeof(int));
    int *heap2 = (int*)malloc(sizeof(int));
    
    printf("\nHeap variables:\n");
    printf("heap1: %p\n", (void*)heap1);
    printf("heap2: %p\n", (void*)heap2);
    printf("Difference: %ld bytes\n", 
           (char*)heap2 - (char*)heap1);
    
    free(heap1);
    free(heap2);
}

int main() {
    printf("Memory Segments:\n");
    printf("TEXT (code):  %p\n", (void*)main);
    printf("DATA:         %p\n", (void*)&data_var);
    printf("BSS:          %p\n", (void*)&bss_var);
    
    demonstrate_stack();
    demonstrate_heap();
    
    return 0;
}
```

**Characteristics of Each Segment:**

```c
// 1. TEXT SEGMENT
// - Read-only (attempting to modify causes crash)
// - Contains compiled code
// - Shared among multiple instances of program

// 2. DATA SEGMENT
int initialized_global = 42;  // Stored in DATA
static int initialized_static = 100;  // Stored in DATA
// - Read-write
// - Fixed size (known at compile time)
// - Initialized to specified values

// 3. BSS SEGMENT
int uninitialized_global;  // Stored in BSS, initialized to 0
static int uninitialized_static;  // Stored in BSS, initialized to 0
// - Read-write
// - Fixed size (known at compile time)
// - Automatically initialized to 0

// 4. HEAP
void heap_example() {
    int *ptr = (int*)malloc(100 * sizeof(int));  // Allocated on heap
    // - Read-write
    // - Dynamic size (determined at runtime)
    // - Manual management (malloc/free)
    // - Grows upward (toward higher addresses)
    // - Slower allocation than stack
    free(ptr);
}

// 5. STACK
void stack_example() {
    int local = 10;  // Allocated on stack
    char buffer[100];  // Allocated on stack
    // - Read-write
    // - Automatic management (created/destroyed with function)
    // - Grows downward (toward lower addresses)
    // - Fast allocation
    // - Limited size (typically 1-8 MB)
}
```

**Stack vs Heap Comparison:**

```c
void compare_stack_heap() {
    // STACK allocation
    int stack_array[1000];  // Fast, automatic cleanup
    // Pros: Fast, automatic
    // Cons: Limited size, scope-bound
    
    // HEAP allocation
    int *heap_array = (int*)malloc(1000 * sizeof(int));
    // Pros: Large size, flexible lifetime
    // Cons: Slower, manual management, fragmentation
    
    // Use stack_array...
    
    // Must free heap memory
    free(heap_array);
}
```

**Common Interview Questions:**

**Q: "Where is a string literal stored?"**
```c
char *str = "Hello";  // "Hello" stored in TEXT segment (read-only)
// str[0] = 'h';  // CRASH! Attempting to modify read-only memory

char str2[] = "Hello";  // "Hello" copied to STACK (read-write)
str2[0] = 'h';  // OK! Modifying stack memory
```

**Q: "What happens to local variables after function returns?"**
```c
int* dangerous_function() {
    int local = 10;
    return &local;  // DANGER! Returning address of stack variable
}  // local is destroyed here

int main() {
    int *ptr = dangerous_function();
    // *ptr is now dangling pointer!
    // printf("%d\n", *ptr);  // Undefined behavior
    return 0;
}
```

---

### Q8: What is stack overflow? How to prevent it?

**Simple Answer:**
Stack overflow occurs when the stack memory is exhausted, usually due to:
1. Too many function calls (deep recursion)
2. Large local variables
3. Infinite recursion

**Detailed Explanation:**

**Causes of Stack Overflow:**

```c
// Cause 1: Infinite Recursion
void infinite_recursion() {
    infinite_recursion();  // Never stops!
}  // STACK OVERFLOW!

// Cause 2: Deep Recursion
int factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1);
}
// factorial(100000);  // STACK OVERFLOW!

// Cause 3: Large Local Arrays
void large_local_array() {
    int huge_array[1000000];  // 4 MB on stack!
}  // STACK OVERFLOW!

// Cause 4: Many Local Variables
void many_locals() {
    int a, b, c, d, e, f, g, h, i, j;
    char buffer1[1000];
    char buffer2[1000];
    char buffer3[1000];
    // ... many more
}  // Possible STACK OVERFLOW
```

**How Stack Overflow Happens:**

```
Stack Memory (Limited, e.g., 1 MB):

High Address (Stack Top)
┌─────────────────┐
│   Available     │
│                 │
├─────────────────┤
│  Function 3     │  ← Current function
│  Local vars     │
├─────────────────┤
│  Function 2     │
│  Local vars     │
├─────────────────┤
│  Function 1     │
│  Local vars     │
├─────────────────┤
│     main()      │
│  Local vars     │
└─────────────────┘
Low Address (Stack Bottom)

When stack grows beyond limit → STACK OVERFLOW!
```

**Prevention Methods:**

**1. Limit Recursion Depth**

```c
// Bad: Unlimited recursion
int factorial_bad(int n) {
    if (n == 0) return 1;
    return n * factorial_bad(n - 1);
}

// Good: Iterative approach
int factorial_good(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}

// Good: Tail recursion with limit
int factorial_safe(int n, int limit) {
    if (limit <= 0) {
        printf("Recursion limit reached!\n");
        return -1;
    }
    if (n == 0) return 1;
    return n * factorial_safe(n - 1, limit - 1);
}
```

**2. Use Heap for Large Data**

```c
// Bad: Large array on stack
void process_data_bad() {
    int large_array[100000];  // 400 KB on stack!
    // Process data...
}

// Good: Allocate on heap
void process_data_good() {
    int *large_array = (int*)malloc(100000 * sizeof(int));
    if (large_array == NULL) {
        printf("Allocation failed\n");
        return;
    }
    
    // Process data...
    
    free(large_array);
}
```

**3. Check Stack Usage (Embedded Systems)**

```c
// For embedded systems with RTOS
#include "FreeRTOS.h"
#include "task.h"

void monitor_stack_usage(TaskHandle_t task) {
    UBaseType_t stack_remaining = uxTaskGetStackHighWaterMark(task);
    
    printf("Stack remaining: %u words\n", stack_remaining);
    
    if (stack_remaining < 50) {
        printf("WARNING: Stack nearly full!\n");
    }
}

// Create task with appropriate stack size
void create_task_with_stack() {
    xTaskCreate(
        my_task_function,
        "MyTask",
        512,  // Stack size in words (adjust as needed)
        NULL,
        1,
        NULL
    );
}
```

**4. Enable Stack Overflow Detection**

```c
// In FreeRTOSConfig.h
#define configCHECK_FOR_STACK_OVERFLOW 2

// Implement hook function
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    printf("STACK OVERFLOW in task: %s\n", pcTaskName);
    // Log error, reset system, etc.
    while(1);  // Halt
}
```

**5. Use Static Analysis Tools**

```c
// Tools that can detect potential stack overflow:
// - PC-Lint
// - Coverity
// - Cppcheck
// - GCC with -Wstack-usage=<limit>

// Compile with warning:
// gcc -Wstack-usage=1024 program.c
```

**Real-World Example:**

```c
// Embedded system with limited stack
#define MAX_RECURSION_DEPTH 10

int safe_recursive_function(int n, int depth) {
    // Check recursion depth
    if (depth > MAX_RECURSION_DEPTH) {
        printf("Max recursion depth exceeded!\n");
        return -1;
    }
    
    if (n == 0) {
        return 1;
    }
    
    return n * safe_recursive_function(n - 1, depth + 1);
}

// Usage
int result = safe_recursive_function(5, 0);
```

**Stack Size Configuration:**

```c
// Typical stack sizes:
// - Desktop: 1-8 MB (configurable)
// - Embedded RTOS task: 256-2048 bytes
// - Microcontroller: 1-4 KB total

// Check stack size (Linux)
// ulimit -s  // Shows stack size in KB

// Set stack size (Linux)
// ulimit -s 8192  // Set to 8 MB
```

---

## 🔌 EMBEDDED C BASICS

### Q9: What is `volatile` keyword? When to use it?

**Simple Answer:**
`volatile` tells the compiler: "This variable can change unexpectedly, don't optimize it."

**Detailed Explanation:**

**Without volatile (Problem):**

```c
// Hardware register at fixed address
#define GPIO_DATA_REG (*(unsigned int*)0x40020000)

// Without volatile
void wait_for_button() {
    unsigned int status = GPIO_DATA_REG;
    
    while (status == 0) {
        // Compiler thinks: "status never changes in loop"
        // Optimizes to: while(1) { }  // Infinite loop!
    }
}
```

**With volatile (Solution):**

```c
// Correct: Use volatile
#define GPIO_DATA_REG (*(volatile unsigned int*)0x40020000)

void wait_for_button() {
    volatile unsigned int status;
    
    while (status == 0) {
        status = GPIO_DATA_REG;
        // Compiler reads from hardware every time
    }
}
```

**When to Use volatile:**

**1. Hardware Registers**

```c
// Memory-mapped I/O
volatile uint32_t *GPIO_ODR = (volatile uint32_t*)0x40020014;
volatile uint32_t *ADC_DR = (volatile uint32_t*)0x40012040;

void toggle_led() {
    *GPIO_ODR ^= (1 << 5);  // Toggle bit 5
}

uint16_t read_adc() {
    return (uint16_t)(*ADC_DR);  // Read ADC value
}
```

**2. ISR (Interrupt Service Routine) Shared Variables**

```c
// Shared between ISR and main code
volatile uint8_t button_pressed = 0;
volatile uint32_t tick_count = 0;

// ISR
void EXTI0_IRQHandler(void) {
    button_pressed = 1;  // Set by ISR
    EXTI_ClearFlag();
}

void SysTick_Handler(void) {
    tick_count++;  // Incremented by ISR
}

// Main code
int main() {
    while (1) {
        if (button_pressed) {  // Read by main
            button_pressed = 0;
            printf("Button pressed!\n");
        }
        
        printf("Ticks: %lu\n", tick_count);  // Read by main
    }
}
```

**3. Multi-threaded/RTOS Shared Variables**

```c
// Shared between tasks
volatile int sensor_data = 0;
volatile bool data_ready = false;

// Task 1: Producer
void sensor_task(void *params) {
    while (1) {
        sensor_data = read_sensor();  // Written by task 1
        data_ready = true;
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Task 2: Consumer
void processing_task(void *params) {
    while (1) {
        if (data_ready) {  // Read by task 2
            process_data(sensor_data);
            data_ready = false;
        }
        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```

**4. Watchdog Timer**

```c
volatile uint32_t *WATCHDOG_REG = (volatile uint32_t*)0x40003000;

void feed_watchdog() {
    *WATCHDOG_REG = 0xAAAA;  // Must write every time
}

int main() {
    while (1) {
        do_work();
        feed_watchdog();  // Prevent system reset
    }
}
```

**What volatile Does NOT Do:**

```c
// volatile does NOT provide:
// 1. Atomicity
volatile int counter = 0;

void increment() {
    counter++;  // NOT atomic! (read-modify-write)
    // Can be interrupted between read and write
}

// 2. Thread safety
volatile int shared_var = 0;

void task1() {
    shared_var = 10;  // NOT thread-safe
}

void task2() {
    shared_var = 20;  // Race condition possible
}

// 3. Memory barriers (on some architectures)
// May need additional synchronization
```

**Correct Usage Examples:**

```c
// Example 1: Status register polling
volatile uint32_t *UART_SR = (volatile uint32_t*)0x40013800;

void uart_send_byte(uint8_t data) {
    // Wait for TX empty
    while ((*UART_SR & 0x80) == 0) {
        // volatile ensures we read register every time
    }
    
    // Send data
    *UART_DR = data;
}

// Example 2: Delay loop (though better to use timer)
void delay_ms(volatile uint32_t ms) {
    volatile uint32_t count = ms * 1000;
    while (count--) {
        // volatile prevents optimization
    }
}

// Example 3: Flag between ISR and main
volatile bool adc_conversion_complete = false;

void ADC_IRQHandler(void) {
    adc_conversion_complete = true;
}

int main() {
    start_adc_conversion();
    
    while (!adc_conversion_complete) {
        // Wait for conversion
    }
    
    uint16_t result = read_adc_result();
    return 0;
}
```

**Common Interview Question:**
"Why use volatile for hardware registers?"

```c
// Without volatile:
unsigned int *reg = (unsigned int*)0x40020000;
*reg = 0x01;  // Write 1
*reg = 0x02;  // Write 2

// Compiler might optimize to just:
*reg = 0x02;  // Only one write!

// With volatile:
volatile unsigned int *reg = (volatile unsigned int*)0x40020000;
*reg = 0x01;  // Write 1 (actually happens)
*reg = 0x02;  // Write 2 (actually happens)
// Both writes occur as written
```

---

## 🎯 FINAL TIPS FOR INTERVIEW

### Key Points to Remember:

**1. C Programming Basics:**
- Understand data types and their sizes
- Know the difference between signed/unsigned
- Master pointers and their uses
- Understand memory segments

**2. Embedded Specific:**
- Always use `volatile` for hardware registers
- Understand ISR constraints (keep short, no blocking)
- Know memory-mapped I/O concept
- Understand stack vs heap trade-offs

**3. Common Mistakes to Avoid:**
- Uninitialized pointers
- Memory leaks
- Stack overflow from large local arrays
- Not checking malloc return value
- Forgetting to use volatile

**4. Interview Strategy:**
- Start with simple explanation
- Give code examples
- Explain trade-offs
- Mention real-world use cases
- Ask clarifying questions

---

## 🎊 YOU'RE READY!

With these basic concepts mastered, you have a strong foundation for embedded C interviews. Practice the code examples, understand the concepts, and you'll do great!

**Good luck! 💪**

---

*Last Updated: April 7, 2026*
*Prepared for Embedded Engineers with 2.5 years experience*
*Focus: Basic to Intermediate Concepts with Detailed Explanations*