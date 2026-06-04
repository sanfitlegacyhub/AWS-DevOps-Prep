# 💻 Embedded C Coding Examples
## Practical Programming Challenges for Interviews

---

## 📋 Table of Contents
1. [Bit Manipulation](#bit-manipulation)
2. [String Manipulation](#string-manipulation)
3. [Array Problems](#array-problems)
4. [Linked List](#linked-list)
5. [Circular Buffer](#circular-buffer)
6. [State Machine](#state-machine)
7. [Hardware Interface](#hardware-interface)
8. [Memory Management](#memory-management)
9. [Algorithm Problems](#algorithm-problems)
10. [Real-World Embedded Examples](#real-world-embedded-examples)

---

## 🔢 BIT MANIPULATION

### Example 1: Set, Clear, Toggle, Check Bit

```c
#include <stdio.h>
#include <stdint.h>

// Set bit at position n
uint32_t set_bit(uint32_t num, uint8_t pos) {
    return num | (1 << pos);
}

// Clear bit at position n
uint32_t clear_bit(uint32_t num, uint8_t pos) {
    return num & ~(1 << pos);
}

// Toggle bit at position n
uint32_t toggle_bit(uint32_t num, uint8_t pos) {
    return num ^ (1 << pos);
}

// Check if bit is set
uint8_t check_bit(uint32_t num, uint8_t pos) {
    return (num & (1 << pos)) != 0;
}

// Test function
int main() {
    uint32_t num = 0b00001010;  // Binary: 10 (decimal)
    
    printf("Original: 0x%X (%u)\n", num, num);
    
    // Set bit 0
    num = set_bit(num, 0);
    printf("After set bit 0: 0x%X (%u)\n", num, num);  // 11
    
    // Clear bit 1
    num = clear_bit(num, 1);
    printf("After clear bit 1: 0x%X (%u)\n", num, num);  // 9
    
    // Toggle bit 3
    num = toggle_bit(num, 3);
    printf("After toggle bit 3: 0x%X (%u)\n", num, num);  // 1
    
    // Check bit 0
    if (check_bit(num, 0)) {
        printf("Bit 0 is SET\n");
    }
    
    return 0;
}
```

**Output:**
```
Original: 0xA (10)
After set bit 0: 0xB (11)
After clear bit 1: 0x9 (9)
After toggle bit 3: 0x1 (1)
Bit 0 is SET
```

---

### Example 2: Count Set Bits (Population Count)

```c
#include <stdio.h>
#include <stdint.h>

// Method 1: Loop through each bit
int count_set_bits_v1(uint32_t n) {
    int count = 0;
    while (n) {
        count += n & 1;
        n >>= 1;
    }
    return count;
}

// Method 2: Brian Kernighan's Algorithm (Faster)
int count_set_bits_v2(uint32_t n) {
    int count = 0;
    while (n) {
        n &= (n - 1);  // Clear rightmost set bit
        count++;
    }
    return count;
}

// Method 3: Lookup table (Fastest for repeated calls)
uint8_t bit_count_table[256];

void init_bit_count_table() {
    for (int i = 0; i < 256; i++) {
        bit_count_table[i] = (i & 1) + bit_count_table[i / 2];
    }
}

int count_set_bits_v3(uint32_t n) {
    return bit_count_table[n & 0xFF] +
           bit_count_table[(n >> 8) & 0xFF] +
           bit_count_table[(n >> 16) & 0xFF] +
           bit_count_table[(n >> 24) & 0xFF];
}

int main() {
    uint32_t num = 0b11010110;  // 6 set bits
    
    printf("Number: 0x%X\n", num);
    printf("Set bits (v1): %d\n", count_set_bits_v1(num));
    printf("Set bits (v2): %d\n", count_set_bits_v2(num));
    
    init_bit_count_table();
    printf("Set bits (v3): %d\n", count_set_bits_v3(num));
    
    return 0;
}
```

---

### Example 3: Swap Nibbles in a Byte

```c
#include <stdio.h>
#include <stdint.h>

// Swap upper and lower nibbles
uint8_t swap_nibbles(uint8_t byte) {
    return ((byte & 0x0F) << 4) | ((byte & 0xF0) >> 4);
}

int main() {
    uint8_t byte = 0xAB;  // 1010 1011
    
    printf("Original: 0x%02X\n", byte);
    
    byte = swap_nibbles(byte);
    printf("After swap: 0x%02X\n", byte);  // 0xBA (1011 1010)
    
    return 0;
}
```

---

### Example 4: Check if Number is Power of 2

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

bool is_power_of_2(uint32_t n) {
    // Power of 2 has only one bit set
    // n & (n-1) clears the rightmost set bit
    return (n != 0) && ((n & (n - 1)) == 0);
}

int main() {
    uint32_t numbers[] = {1, 2, 3, 4, 5, 8, 16, 17, 32, 64, 100};
    
    for (int i = 0; i < sizeof(numbers)/sizeof(numbers[0]); i++) {
        printf("%u is %s power of 2\n", 
               numbers[i], 
               is_power_of_2(numbers[i]) ? "a" : "NOT a");
    }
    
    return 0;
}
```

---

### Example 5: Reverse Bits

```c
#include <stdio.h>
#include <stdint.h>

// Reverse bits of a 32-bit integer
uint32_t reverse_bits(uint32_t n) {
    uint32_t result = 0;
    
    for (int i = 0; i < 32; i++) {
        result <<= 1;           // Shift result left
        result |= (n & 1);      // Add LSB of n
        n >>= 1;                // Shift n right
    }
    
    return result;
}

// Faster method using swap and merge
uint32_t reverse_bits_fast(uint32_t n) {
    // Swap adjacent bits
    n = ((n & 0xAAAAAAAA) >> 1) | ((n & 0x55555555) << 1);
    
    // Swap adjacent pairs
    n = ((n & 0xCCCCCCCC) >> 2) | ((n & 0x33333333) << 2);
    
    // Swap adjacent nibbles
    n = ((n & 0xF0F0F0F0) >> 4) | ((n & 0x0F0F0F0F) << 4);
    
    // Swap adjacent bytes
    n = ((n & 0xFF00FF00) >> 8) | ((n & 0x00FF00FF) << 8);
    
    // Swap adjacent 16-bit blocks
    n = (n >> 16) | (n << 16);
    
    return n;
}

int main() {
    uint32_t num = 0x12345678;
    
    printf("Original:  0x%08X\n", num);
    printf("Reversed:  0x%08X\n", reverse_bits(num));
    printf("Fast Rev:  0x%08X\n", reverse_bits_fast(num));
    
    return 0;
}
```

---

## 📝 STRING MANIPULATION

### Example 6: Reverse a String

```c
#include <stdio.h>
#include <string.h>

// In-place string reversal
void reverse_string(char *str) {
    if (str == NULL) return;
    
    int len = strlen(str);
    int start = 0;
    int end = len - 1;
    
    while (start < end) {
        // Swap characters
        char temp = str[start];
        str[start] = str[end];
        str[end] = temp;
        
        start++;
        end--;
    }
}

int main() {
    char str[] = "Hello World";
    
    printf("Original: %s\n", str);
    reverse_string(str);
    printf("Reversed: %s\n", str);
    
    return 0;
}
```

---

### Example 7: Check if String is Palindrome

```c
#include <stdio.h>
#include <string.h>
#include <stdbool.h>
#include <ctype.h>

bool is_palindrome(const char *str) {
    if (str == NULL) return false;
    
    int left = 0;
    int right = strlen(str) - 1;
    
    while (left < right) {
        // Skip non-alphanumeric characters
        while (left < right && !isalnum(str[left])) {
            left++;
        }
        while (left < right && !isalnum(str[right])) {
            right--;
        }
        
        // Compare characters (case-insensitive)
        if (tolower(str[left]) != tolower(str[right])) {
            return false;
        }
        
        left++;
        right--;
    }
    
    return true;
}

int main() {
    const char *test_strings[] = {
        "racecar",
        "A man, a plan, a canal: Panama",
        "hello",
        "Madam",
        "12321"
    };
    
    for (int i = 0; i < 5; i++) {
        printf("\"%s\" is %s palindrome\n", 
               test_strings[i],
               is_palindrome(test_strings[i]) ? "a" : "NOT a");
    }
    
    return 0;
}
```

---

### Example 8: String to Integer (atoi)

```c
#include <stdio.h>
#include <ctype.h>
#include <limits.h>

int my_atoi(const char *str) {
    if (str == NULL) return 0;
    
    int result = 0;
    int sign = 1;
    int i = 0;
    
    // Skip whitespace
    while (isspace(str[i])) {
        i++;
    }
    
    // Handle sign
    if (str[i] == '-' || str[i] == '+') {
        sign = (str[i] == '-') ? -1 : 1;
        i++;
    }
    
    // Convert digits
    while (isdigit(str[i])) {
        int digit = str[i] - '0';
        
        // Check for overflow
        if (result > (INT_MAX - digit) / 10) {
            return (sign == 1) ? INT_MAX : INT_MIN;
        }
        
        result = result * 10 + digit;
        i++;
    }
    
    return sign * result;
}

int main() {
    const char *test_cases[] = {
        "123",
        "-456",
        "  789",
        "+42",
        "  -0012",
        "4193 with words"
    };
    
    for (int i = 0; i < 6; i++) {
        printf("\"%s\" -> %d\n", test_cases[i], my_atoi(test_cases[i]));
    }
    
    return 0;
}
```

---

## 📊 ARRAY PROBLEMS

### Example 9: Find Maximum and Minimum in Array

```c
#include <stdio.h>
#include <limits.h>

typedef struct {
    int min;
    int max;
} MinMax;

MinMax find_min_max(int arr[], int size) {
    MinMax result = {INT_MAX, INT_MIN};
    
    if (arr == NULL || size == 0) {
        return result;
    }
    
    for (int i = 0; i < size; i++) {
        if (arr[i] < result.min) {
            result.min = arr[i];
        }
        if (arr[i] > result.max) {
            result.max = arr[i];
        }
    }
    
    return result;
}

int main() {
    int arr[] = {5, 2, 9, 1, 7, 6, 3};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    MinMax result = find_min_max(arr, size);
    
    printf("Array: ");
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    printf("Min: %d\n", result.min);
    printf("Max: %d\n", result.max);
    
    return 0;
}
```

---

### Example 10: Rotate Array

```c
#include <stdio.h>

// Helper function to reverse array
void reverse(int arr[], int start, int end) {
    while (start < end) {
        int temp = arr[start];
        arr[start] = arr[end];
        arr[end] = temp;
        start++;
        end--;
    }
}

// Rotate array to right by k positions
void rotate_array(int arr[], int size, int k) {
    if (arr == NULL || size == 0) return;
    
    k = k % size;  // Handle k > size
    
    // Reverse entire array
    reverse(arr, 0, size - 1);
    
    // Reverse first k elements
    reverse(arr, 0, k - 1);
    
    // Reverse remaining elements
    reverse(arr, k, size - 1);
}

void print_array(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
}

int main() {
    int arr[] = {1, 2, 3, 4, 5, 6, 7};
    int size = sizeof(arr) / sizeof(arr[0]);
    int k = 3;
    
    printf("Original array: ");
    print_array(arr, size);
    
    rotate_array(arr, size, k);
    
    printf("After rotating by %d: ", k);
    print_array(arr, size);
    
    return 0;
}
```

---

## 🔗 LINKED LIST

### Example 11: Complete Linked List Implementation

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

// Create new node
Node* create_node(int data) {
    Node *new_node = (Node*)malloc(sizeof(Node));
    if (new_node == NULL) {
        printf("Memory allocation failed\n");
        return NULL;
    }
    new_node->data = data;
    new_node->next = NULL;
    return new_node;
}

// Insert at beginning
void insert_at_beginning(Node **head, int data) {
    Node *new_node = create_node(data);
    if (new_node == NULL) return;
    
    new_node->next = *head;
    *head = new_node;
}

// Insert at end
void insert_at_end(Node **head, int data) {
    Node *new_node = create_node(data);
    if (new_node == NULL) return;
    
    if (*head == NULL) {
        *head = new_node;
        return;
    }
    
    Node *temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = new_node;
}

// Delete node with given value
void delete_node(Node **head, int data) {
    if (*head == NULL) return;
    
    // If head node contains the data
    if ((*head)->data == data) {
        Node *temp = *head;
        *head = (*head)->next;
        free(temp);
        return;
    }
    
    Node *current = *head;
    Node *prev = NULL;
    
    while (current != NULL && current->data != data) {
        prev = current;
        current = current->next;
    }
    
    if (current == NULL) {
        printf("Node not found\n");
        return;
    }
    
    prev->next = current->next;
    free(current);
}

// Reverse linked list
void reverse_list(Node **head) {
    Node *prev = NULL;
    Node *current = *head;
    Node *next = NULL;
    
    while (current != NULL) {
        next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }
    
    *head = prev;
}

// Find middle element
Node* find_middle(Node *head) {
    Node *slow = head;
    Node *fast = head;
    
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    return slow;
}

// Print list
void print_list(Node *head) {
    Node *current = head;
    while (current != NULL) {
        printf("%d -> ", current->data);
        current = current->next;
    }
    printf("NULL\n");
}

// Free entire list
void free_list(Node **head) {
    Node *current = *head;
    Node *next;
    
    while (current != NULL) {
        next = current->next;
        free(current);
        current = next;
    }
    
    *head = NULL;
}

int main() {
    Node *head = NULL;
    
    // Insert elements
    insert_at_end(&head, 10);
    insert_at_end(&head, 20);
    insert_at_end(&head, 30);
    insert_at_beginning(&head, 5);
    insert_at_end(&head, 40);
    
    printf("List: ");
    print_list(head);
    
    // Find middle
    Node *middle = find_middle(head);
    printf("Middle element: %d\n", middle->data);
    
    // Reverse list
    reverse_list(&head);
    printf("Reversed list: ");
    print_list(head);
    
    // Delete node
    delete_node(&head, 20);
    printf("After deleting 20: ");
    print_list(head);
    
    // Free memory
    free_list(&head);
    
    return 0;
}
```

---

## 🔄 CIRCULAR BUFFER

### Example 12: Circular Buffer Implementation

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

#define BUFFER_SIZE 8

typedef struct {
    uint8_t buffer[BUFFER_SIZE];
    uint8_t head;
    uint8_t tail;
    uint8_t count;
} CircularBuffer;

// Initialize buffer
void cb_init(CircularBuffer *cb) {
    cb->head = 0;
    cb->tail = 0;
    cb->count = 0;
}

// Check if buffer is full
bool cb_is_full(CircularBuffer *cb) {
    return (cb->count == BUFFER_SIZE);
}

// Check if buffer is empty
bool cb_is_empty(CircularBuffer *cb) {
    return (cb->count == 0);
}

// Write data to buffer
bool cb_write(CircularBuffer *cb, uint8_t data) {
    if (cb_is_full(cb)) {
        return false;  // Buffer full
    }
    
    cb->buffer[cb->head] = data;
    cb->head = (cb->head + 1) % BUFFER_SIZE;
    cb->count++;
    
    return true;
}

// Read data from buffer
bool cb_read(CircularBuffer *cb, uint8_t *data) {
    if (cb_is_empty(cb)) {
        return false;  // Buffer empty
    }
    
    *data = cb->buffer[cb->tail];
    cb->tail = (cb->tail + 1) % BUFFER_SIZE;
    cb->count--;
    
    return true;
}

// Print buffer contents
void cb_print(CircularBuffer *cb) {
    printf("Buffer [head=%d, tail=%d, count=%d]: ", 
           cb->head, cb->tail, cb->count);
    
    if (cb_is_empty(cb)) {
        printf("EMPTY\n");
        return;
    }
    
    uint8_t index = cb->tail;
    for (uint8_t i = 0; i < cb->count; i++) {
        printf("%d ", cb->buffer[index]);
        index = (index + 1) % BUFFER_SIZE;
    }
    printf("\n");
}

int main() {
    CircularBuffer cb;
    cb_init(&cb);
    
    printf("=== Circular Buffer Test ===\n\n");
    
    // Write data
    printf("Writing data...\n");
    for (uint8_t i = 1; i <= 5; i++) {
        cb_write(&cb, i * 10);
    }
    cb_print(&cb);
    
    // Read some data
    printf("\nReading 2 elements...\n");
    uint8_t data;
    cb_read(&cb, &data);
    printf("Read: %d\n", data);
    cb_read(&cb, &data);
    printf("Read: %d\n", data);
    cb_print(&cb);
    
    // Write more data
    printf("\nWriting more data...\n");
    for (uint8_t i = 6; i <= 10; i++) {
        if (!cb_write(&cb, i * 10)) {
            printf("Buffer full! Cannot write %d\n", i * 10);
        }
    }
    cb_print(&cb);
    
    return 0;
}
```

---

## 🎰 STATE MACHINE

### Example 13: Traffic Light State Machine

```c
#include <stdio.h>
#include <stdint.h>

// States
typedef enum {
    STATE_RED,
    STATE_YELLOW,
    STATE_GREEN
} TrafficLightState;

// Events
typedef enum {
    EVENT_TIMER_EXPIRED,
    EVENT_EMERGENCY,
    EVENT_RESET
} TrafficLightEvent;

// State machine structure
typedef struct {
    TrafficLightState current_state;
    uint32_t timer;
} TrafficLightSM;

// State durations (in seconds)
#define RED_DURATION    30
#define YELLOW_DURATION 5
#define GREEN_DURATION  25

// Initialize state machine
void sm_init(TrafficLightSM *sm) {
    sm->current_state = STATE_RED;
    sm->timer = RED_DURATION;
}

// Process event
void sm_process_event(TrafficLightSM *sm, TrafficLightEvent event) {
    switch (sm->current_state) {
        case STATE_RED:
            printf("RED light ON\n");
            if (event == EVENT_TIMER_EXPIRED) {
                sm->current_state = STATE_GREEN;
                sm->timer = GREEN_DURATION;
                printf("Transition: RED -> GREEN\n");
            }
            break;
            
        case STATE_YELLOW:
            printf("YELLOW light ON\n");
            if (event == EVENT_TIMER_EXPIRED) {
                sm->current_state = STATE_RED;
                sm->timer = RED_DURATION;
                printf("Transition: YELLOW -> RED\n");
            }
            break;
            
        case STATE_GREEN:
            printf("GREEN light ON\n");
            if (event == EVENT_TIMER_EXPIRED) {
                sm->current_state = STATE_YELLOW;
                sm->timer = YELLOW_DURATION;
                printf("Transition: GREEN -> YELLOW\n");
            }
            break;
    }
}

int main() {
    TrafficLightSM sm;
    sm_init(&sm);
    
    printf("=== Traffic Light State Machine ===\n\n");
    
    // Simulate state transitions
    sm_process_event(&sm, EVENT_TIMER_EXPIRED);
    sm_process_event(&sm, EVENT_TIMER_EXPIRED);
    sm_process_event(&sm, EVENT_TIMER_EXPIRED);
    
    return 0;
}
```

---

## 🔌 HARDWARE INTERFACE

### Example 14: GPIO Control (Simulated)

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

// Simulated GPIO registers
typedef struct {
    volatile uint32_t MODER;    // Mode register
    volatile uint32_t ODR;      // Output data register
    volatile uint32_t IDR;      // Input data register
} GPIO_TypeDef;

// Simulated GPIO port
GPIO_TypeDef GPIOA_Sim = {0};
#define GPIOA (&GPIOA_Sim)

// GPIO modes
#define GPIO_MODE_INPUT  0
#define GPIO_MODE_OUTPUT 1

// Initialize GPIO pin
void gpio_init(GPIO_TypeDef *gpio, uint8_t pin, uint8_t mode) {
    gpio->MODER &= ~(0x3 << (pin * 2));
    gpio->MODER |= (mode << (pin * 2));
    printf("GPIO Pin %d initialized as %s\n", 
           pin, mode == GPIO_MODE_OUTPUT ? "OUTPUT" : "INPUT");
}

// Set GPIO pin
void gpio_set(GPIO_TypeDef *gpio, uint8_t pin) {
    gpio->ODR |= (1 << pin);
    printf("GPIO Pin %d SET (HIGH)\n", pin);
}

// Clear GPIO pin
void gpio_clear(GPIO_TypeDef *gpio, uint8_t pin) {
    gpio->ODR &= ~(1 << pin);
    printf("GPIO Pin %d CLEARED (LOW)\n", pin);
}

// Toggle GPIO pin
void gpio_toggle(GPIO_TypeDef *gpio, uint8_t pin) {
    gpio->ODR ^= (1 << pin);
    printf("GPIO Pin %d TOGGLED\n", pin);
}

int main() {
    printf("=== GPIO Control Example ===\n\n");
    
    gpio_init(GPIOA, 5, GPIO_MODE_OUTPUT);
    gpio_set(GPIOA, 5);
    gpio_clear(GPIOA, 5);
    gpio_toggle(GPIOA, 5);
    
    return 0;
}
```

---

## 💾 MEMORY MANAGEMENT

### Example 15: Memory Pool Allocator

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

#define POOL_BLOCK_SIZE 64
#define POOL_NUM_BLOCKS 10

typedef struct {
    uint8_t data[POOL_BLOCK_SIZE];
    bool in_use;
} MemoryBlock;

typedef struct {
    MemoryBlock blocks[POOL_NUM_BLOCKS];
    uint32_t allocated_count;
} MemoryPool;

// Initialize memory pool
void pool_init(MemoryPool *pool) {
    for (int i = 0; i < POOL_NUM_BLOCKS; i++) {
        pool->blocks[i].in_use = false;
    }
    pool->allocated_count = 0;
}

// Allocate block from pool
void* pool_alloc(MemoryPool *pool) {
    for (int i = 0; i < POOL_NUM_BLOCKS; i++) {
        if (!pool->blocks[i].in_use) {
            pool->blocks[i].in_use = true;
            pool->allocated_count++;
            printf("Allocated block %d\n", i);
            return pool->blocks[i].data;
        }
    }
    printf("Pool exhausted!\n");
    return NULL;
}

// Free block back to pool
void pool_free(MemoryPool *pool, void *ptr) {
    if (ptr == NULL) return;
    
    for (int i = 0; i < POOL_NUM_BLOCKS; i++) {
        if (pool->blocks[i].data == ptr) {
            pool->blocks[i].in_use = false;
            pool->allocated_count--;
            printf("Freed block %d\n", i);
            return;
        }
    }
}

int main() {
    MemoryPool pool;
    pool_init(&pool);
    
    void *ptr1 = pool_alloc(&pool);
    void *ptr2 = pool_alloc(&pool);
    
    pool_free(&pool, ptr1);
    pool_free(&pool, ptr2);
    
    return 0;
}
```

---

## 🧮 ALGORITHM PROBLEMS

### Example 16: Binary Search

```c
#include <stdio.h>

int binary_search(int arr[], int size, int target) {
    int left = 0;
    int right = size - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        }
        
        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return -1;
}

int main() {
    int arr[] = {2, 5, 8, 12, 16, 23, 38, 45, 56, 67, 78};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    int target = 23;
    int index = binary_search(arr, size, target);
    
    if (index != -1) {
        printf("Found %d at index %d\n", target, index);
    } else {
        printf("%d not found\n", target);
    }
    
    return 0;
}
```

---

## 🌟 REAL-WORLD EMBEDDED EXAMPLES

### Example 17: Debounce Button

```c
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

#define DEBOUNCE_TIME_MS 50

typedef struct {
    bool current_state;
    bool last_state;
    uint32_t last_change_time;
    bool debounced_state;
} Button;

void button_init(Button *btn) {
    btn->current_state = false;
    btn->last_state = false;
    btn->last_change_time = 0;
    btn->debounced_state = false;
}

bool button_update(Button *btn, bool raw_state, uint32_t current_time) {
    btn->current_state = raw_state;
    
    if (btn->current_state != btn->last_state) {
        btn->last_change_time = current_time;
        btn->last_state = btn->current_state;
    }
    
    if ((current_time - btn->last_change_time) > DEBOUNCE_TIME_MS) {
        if (btn->current_state != btn->debounced_state) {
            btn->debounced_state = btn->current_state;
            return true;
        }
    }
    
    return false;
}

int main() {
    Button btn;
    button_init(&btn);
    
    printf("=== Button Debounce Example ===\n");
    
    // Simulate button press
    if (button_update(&btn, true, 100)) {
        printf("Button pressed!\n");
    }
    
    return 0;
}
```

---

## 📚 Summary

This document contains **17 practical coding examples** covering:
- ✅ Bit manipulation techniques
- ✅ String and array operations
- ✅ Data structures (linked lists, circular buffers)
- ✅ State machines
- ✅ Hardware interfaces
- ✅ Memory management
- ✅ Common algorithms
- ✅ Real-world embedded scenarios

**Practice these examples to excel in embedded C interviews!**