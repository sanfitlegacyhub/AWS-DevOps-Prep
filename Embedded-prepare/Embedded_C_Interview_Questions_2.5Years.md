RMCF);
    
    switch (reason) {
        case RESET_WATCHDOG:
            printf("System recovered from watchdog reset\n");
            log_error("Watchdog reset occurred");
            // Increment watchdog reset counter in EEPROM
            break;
        case RESET_SOFTWARE:
            printf("Software reset\n");
            break;
        case RESET_POWER_ON:
            printf("Power-on reset\n");
            break;
        default:
            printf("Unknown reset reason\n");
            break;
    }
}

// Best Practices:
// 1. Set appropriate timeout (not too short, not too long)
// 2. Refresh watchdog only when system is healthy
// 3. Monitor critical tasks
// 4. Log watchdog resets for debugging
// 5. Test watchdog functionality during development
// 6. Consider using both hardware and software watchdogs
```

---

## 📡 COMMUNICATION PROTOCOLS

### Q15: Explain I2C protocol and implement basic read/write

**Answer:**
```c
// I2C (Inter-Integrated Circuit) Protocol
// - 2-wire serial protocol (SDA - Data, SCL - Clock)
// - Master-Slave architecture
// - Multiple slaves on same bus (7-bit or 10-bit addressing)
// - Speeds: Standard (100kHz), Fast (400kHz), Fast+ (1MHz), High-speed (3.4MHz)

// I2C Frame Format:
// [START] [SLAVE_ADDR + R/W] [ACK] [DATA] [ACK] ... [STOP]

#include <stdint.h>
#include <stdbool.h>

// I2C Configuration
#define I2C_TIMEOUT 1000

// I2C Write Single Byte
bool i2c_write_byte(uint8_t slave_addr, uint8_t reg_addr, uint8_t data) {
    // 1. Generate START condition
    I2C_GenerateSTART(I2C1, ENABLE);
    
    // 2. Wait for START condition
    uint32_t timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT)) {
        if (--timeout == 0) return false;
    }
    
    // 3. Send slave address + Write bit
    I2C_Send7bitAddress(I2C1, slave_addr << 1, I2C_Direction_Transmitter);
    
    // 4. Wait for address ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED)) {
        if (--timeout == 0) return false;
    }
    
    // 5. Send register address
    I2C_SendData(I2C1, reg_addr);
    
    // 6. Wait for data ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) {
        if (--timeout == 0) return false;
    }
    
    // 7. Send data
    I2C_SendData(I2C1, data);
    
    // 8. Wait for data ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) {
        if (--timeout == 0) return false;
    }
    
    // 9. Generate STOP condition
    I2C_GenerateSTOP(I2C1, ENABLE);
    
    return true;
}

// I2C Read Single Byte
bool i2c_read_byte(uint8_t slave_addr, uint8_t reg_addr, uint8_t *data) {
    // 1. Generate START condition
    I2C_GenerateSTART(I2C1, ENABLE);
    
    // 2. Wait for START
    uint32_t timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT)) {
        if (--timeout == 0) return false;
    }
    
    // 3. Send slave address + Write bit
    I2C_Send7bitAddress(I2C1, slave_addr << 1, I2C_Direction_Transmitter);
    
    // 4. Wait for address ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED)) {
        if (--timeout == 0) return false;
    }
    
    // 5. Send register address
    I2C_SendData(I2C1, reg_addr);
    
    // 6. Wait for data ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED)) {
        if (--timeout == 0) return false;
    }
    
    // 7. Generate repeated START
    I2C_GenerateSTART(I2C1, ENABLE);
    
    // 8. Wait for START
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT)) {
        if (--timeout == 0) return false;
    }
    
    // 9. Send slave address + Read bit
    I2C_Send7bitAddress(I2C1, slave_addr << 1, I2C_Direction_Receiver);
    
    // 10. Wait for address ACK
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_RECEIVER_MODE_SELECTED)) {
        if (--timeout == 0) return false;
    }
    
    // 11. Disable ACK (NACK for last byte)
    I2C_AcknowledgeConfig(I2C1, DISABLE);
    
    // 12. Generate STOP
    I2C_GenerateSTOP(I2C1, ENABLE);
    
    // 13. Wait for data
    timeout = I2C_TIMEOUT;
    while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_RECEIVED)) {
        if (--timeout == 0) return false;
    }
    
    // 14. Read data
    *data = I2C_ReceiveData(I2C1);
    
    // 15. Re-enable ACK
    I2C_AcknowledgeConfig(I2C1, ENABLE);
    
    return true;
}

// I2C Read Multiple Bytes
bool i2c_read_bytes(uint8_t slave_addr, uint8_t reg_addr, uint8_t *buffer, uint8_t length) {
    // Similar to single byte read, but loop for multiple bytes
    // Send ACK for all bytes except last (NACK for last)
    
    // Implementation left as exercise
    return true;
}

// Example: Reading from MPU6050 (Accelerometer/Gyroscope)
#define MPU6050_ADDR 0x68
#define MPU6050_WHO_AM_I 0x75
#define MPU6050_ACCEL_XOUT_H 0x3B

void read_mpu6050(void) {
    uint8_t who_am_i;
    
    // Read WHO_AM_I register
    if (i2c_read_byte(MPU6050_ADDR, MPU6050_WHO_AM_I, &who_am_i)) {
        printf("MPU6050 ID: 0x%02X\n", who_am_i);
    }
    
    // Read accelerometer data (6 bytes)
    uint8_t accel_data[6];
    if (i2c_read_bytes(MPU6050_ADDR, MPU6050_ACCEL_XOUT_H, accel_data, 6)) {
        int16_t accel_x = (accel_data[0] << 8) | accel_data[1];
        int16_t accel_y = (accel_data[2] << 8) | accel_data[3];
        int16_t accel_z = (accel_data[4] << 8) | accel_data[5];
        
        printf("Accel: X=%d, Y=%d, Z=%d\n", accel_x, accel_y, accel_z);
    }
}
```

---

### Q16: Explain SPI protocol and implement basic communication

**Answer:**
```c
// SPI (Serial Peripheral Interface) Protocol
// - 4-wire protocol: MOSI, MISO, SCK, CS/SS
// - Full-duplex communication
// - Master-Slave architecture
// - No addressing (use separate CS for each slave)
// - Faster than I2C (can go up to 50MHz+)

// SPI Modes (Clock Polarity and Phase):
// Mode 0: CPOL=0, CPHA=0 (Sample on rising, shift on falling)
// Mode 1: CPOL=0, CPHA=1 (Shift on rising, sample on falling)
// Mode 2: CPOL=1, CPHA=0 (Sample on falling, shift on rising)
// Mode 3: CPOL=1, CPHA=1 (Shift on falling, sample on rising)

#include <stdint.h>

// SPI Transfer (simultaneous send and receive)
uint8_t spi_transfer(uint8_t data) {
    // Wait for TX buffer empty
    while (!(SPI1->SR & SPI_SR_TXE));
    
    // Send data
    SPI1->DR = data;
    
    // Wait for RX buffer not empty
    while (!(SPI1->SR & SPI_SR_RXNE));
    
    // Read received data
    return SPI1->DR;
}

// SPI Write Single Byte
void spi_write_byte(uint8_t data) {
    spi_transfer(data);
}

// SPI Read Single Byte
uint8_t spi_read_byte(void) {
    return spi_transfer(0xFF);  // Send dummy byte
}

// SPI Write Multiple Bytes
void spi_write_bytes(const uint8_t *data, uint16_t length) {
    for (uint16_t i = 0; i < length; i++) {
        spi_transfer(data[i]);
    }
}

// SPI Read Multiple Bytes
void spi_read_bytes(uint8_t *buffer, uint16_t length) {
    for (uint16_t i = 0; i < length; i++) {
        buffer[i] = spi_transfer(0xFF);
    }
}

// Example: SD Card Communication
#define SD_CS_LOW()   GPIO_ResetBits(GPIOA, GPIO_Pin_4)
#define SD_CS_HIGH()  GPIO_SetBits(GPIOA, GPIO_Pin_4)

// SD Card Command
typedef struct {
    uint8_t cmd;
    uint32_t arg;
    uint8_t crc;
} SD_Command;

uint8_t sd_send_command(SD_Command *cmd) {
    uint8_t response;
    
    // Select SD card
    SD_CS_LOW();
    
    // Send command
    spi_write_byte(cmd->cmd | 0x40);
    spi_write_byte((cmd->arg >> 24) & 0xFF);
    spi_write_byte((cmd->arg >> 16) & 0xFF);
    spi_write_byte((cmd->arg >> 8) & 0xFF);
    spi_write_byte(cmd->arg & 0xFF);
    spi_write_byte(cmd->crc);
    
    // Wait for response (max 8 bytes)
    for (int i = 0; i < 8; i++) {
        response = spi_read_byte();
        if (response != 0xFF) break;
    }
    
    // Deselect SD card
    SD_CS_HIGH();
    
    return response;
}

// Example: NRF24L01 (Wireless Module)
#define NRF_CS_LOW()   GPIO_ResetBits(GPIOB, GPIO_Pin_12)
#define NRF_CS_HIGH()  GPIO_SetBits(GPIOB, GPIO_Pin_12)

// NRF24L01 Commands
#define NRF_CMD_R_REGISTER    0x00
#define NRF_CMD_W_REGISTER    0x20
#define NRF_CMD_R_RX_PAYLOAD  0x61
#define NRF_CMD_W_TX_PAYLOAD  0xA0

// Read register
uint8_t nrf_read_register(uint8_t reg) {
    uint8_t value;
    
    NRF_CS_LOW();
    spi_transfer(NRF_CMD_R_REGISTER | reg);
    value = spi_transfer(0xFF);
    NRF_CS_HIGH();
    
    return value;
}

// Write register
void nrf_write_register(uint8_t reg, uint8_t value) {
    NRF_CS_LOW();
    spi_transfer(NRF_CMD_W_REGISTER | reg);
    spi_transfer(value);
    NRF_CS_HIGH();
}

// Send data
void nrf_send_data(const uint8_t *data, uint8_t length) {
    NRF_CS_LOW();
    spi_transfer(NRF_CMD_W_TX_PAYLOAD);
    spi_write_bytes(data, length);
    NRF_CS_HIGH();
}

// Receive data
void nrf_receive_data(uint8_t *buffer, uint8_t length) {
    NRF_CS_LOW();
    spi_transfer(NRF_CMD_R_RX_PAYLOAD);
    spi_read_bytes(buffer, length);
    NRF_CS_HIGH();
}
```

---

## ⏱️ RTOS (REAL-TIME OPERATING SYSTEMS)

### Q17: Explain FreeRTOS basics and task creation

**Answer:**
```c
// FreeRTOS - Popular RTOS for embedded systems

#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"
#include "semphr.h"

// Task 1: LED Blink
void vTaskLED(void *pvParameters) {
    while (1) {
        GPIO_TogglePin(LED_PORT, LED_PIN);
        vTaskDelay(pdMS_TO_TICKS(500));  // Delay 500ms
    }
}

// Task 2: Read Sensor
void vTaskSensor(void *pvParameters) {
    while (1) {
        uint16_t sensor_value = read_adc();
        printf("Sensor: %d\n", sensor_value);
        vTaskDelay(pdMS_TO_TICKS(1000));  // Delay 1 second
    }
}

// Task 3: UART Communication
void vTaskUART(void *pvParameters) {
    char buffer[64];
    
    while (1) {
        if (uart_receive(buffer, sizeof(buffer))) {
            printf("Received: %s\n", buffer);
            uart_send("ACK\n", 4);
        }
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Main function
int main(void) {
    // Initialize hardware
    system_init();
    
    // Create tasks
    xTaskCreate(
        vTaskLED,           // Task function
        "LED Task",         // Task name
        128,                // Stack size (words)
        NULL,               // Parameters
        1,                  // Priority
        NULL                // Task handle
    );
    
    xTaskCreate(vTaskSensor, "Sensor Task", 256, NULL, 2, NULL);
    xTaskCreate(vTaskUART, "UART Task", 256, NULL, 3, NULL);
    
    // Start scheduler
    vTaskStartScheduler();
    
    // Should never reach here
    while (1);
}

// Queue Example (Inter-task communication)
QueueHandle_t xQueue;

void vProducerTask(void *pvParameters) {
    uint32_t data = 0;
    
    while (1) {
        data++;
        
        // Send data to queue
        if (xQueueSend(xQueue, &data, pdMS_TO_TICKS(100)) == pdPASS) {
            printf("Sent: %lu\n", data);
        }
        
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

void vConsumerTask(void *pvParameters) {
    uint32_t received_data;
    
    while (1) {
        // Receive data from queue
        if (xQueueReceive(xQueue, &received_data, pdMS_TO_TICKS(1000)) == pdPASS) {
            printf("Received: %lu\n", received_data);
        }
    }
}

// Semaphore Example (Synchronization)
SemaphoreHandle_t xSemaphore;

void vTask1(void *pvParameters) {
    while (1) {
        // Wait for semaphore
        if (xSemaphoreTake(xSemaphore, pdMS_TO_TICKS(1000)) == pdTRUE) {
            // Critical section
            printf("Task 1 executing\n");
            
            // Release semaphore
            xSemaphoreGive(xSemaphore);
        }
        
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Mutex Example (Mutual Exclusion)
SemaphoreHandle_t xMutex;
volatile uint32_t shared_resource = 0;

void vTaskA(void *pvParameters) {
    while (1) {
        // Take mutex
        if (xSemaphoreTake(xMutex, portMAX_DELAY) == pdTRUE) {
            // Access shared resource
            shared_resource++;
            printf("Task A: %lu\n", shared_resource);
            
            // Give mutex
            xSemaphoreGive(xMutex);
        }
        
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

// Task Notification (Lightweight alternative to semaphore)
TaskHandle_t xTaskHandle;

void vNotifyingTask(void *pvParameters) {
    while (1) {
        // Notify task
        xTaskNotifyGive(xTaskHandle);
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}

void vNotifiedTask(void *pvParameters) {
    while (1) {
        // Wait for notification
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);
        printf("Notification received\n");
    }
}

// Timer Example (Software timer)
TimerHandle_t xTimer;

void vTimerCallback(TimerHandle_t xTimer) {
    printf("Timer expired\n");
}

void create_timer(void) {
    xTimer = xTimerCreate(
        "MyTimer",              // Timer name
        pdMS_TO_TICKS(1000),    // Period (1 second)
        pdTRUE,                 // Auto-reload
        NULL,                   // Timer ID
        vTimerCallback          // Callback function
    );
    
    if (xTimer != NULL) {
        xTimerStart(xTimer, 0);
    }
}
```

**Key Concepts:**
- **Task**: Independent thread of execution
- **Queue**: FIFO buffer for inter-task communication
- **Semaphore**: Signaling mechanism
- **Mutex**: Mutual exclusion for shared resources
- **Priority**: Higher number = higher priority
- **Scheduler**: Decides which task runs

---

## 🐛 DEBUGGING AND TESTING

### Q18: Common debugging techniques in embedded systems

**Answer:**
```c
// 1. Printf Debugging (UART)
void debug_print(const char *format, ...) {
    char buffer[128];
    va_list args;
    va_start(args, format);
    vsnprintf(buffer, sizeof(buffer), format, args);
    va_end(args);
    uart_send(buffer, strlen(buffer));
}

// Usage
debug_print("Value: %d, Status: 0x%02X\n", value, status);

// 2. LED Debugging (Quick visual feedback)
void debug_led_pattern(uint8_t pattern) {
    for (int i = 0; i < 8; i++) {
        if (pattern & (1 << i)) {
            LED_ON();
        } else {
            LED_OFF();
        }
        delay_ms(200);
    }
}

// 3. Assert Macro
#define ASSERT(condition) \
    do { \
        if (!(condition)) { \
            printf("ASSERT FAILED: %s, line %d\n", __FILE__, __LINE__); \
            while(1);  /* Halt */ \
        } \
    } while(0)

// Usage
ASSERT(ptr != NULL);
ASSERT(value < MAX_VALUE);

// 4. Memory Dump
void memory_dump(const void *addr, size_t len) {
    const uint8_t *p = (const uint8_t *)addr;
    
    printf("Memory dump at 0x%08X:\n", (uint32_t)addr);
    for (size_t i = 0; i < len; i++) {
        if (i % 16 == 0) {
            printf("\n%08X: ", (uint32_t)(p + i));
        }
        printf("%02X ", p[i]);
    }
    printf("\n");
}

// 5. Stack Usage Monitoring
#define STACK_CANARY 0xDEADBEEF

void check_stack_overflow(void) {
    extern uint32_t _stack_start;
    
    if (_stack_start != STACK_CANARY) {
        printf("STACK OVERFLOW DETECTED!\n");
        while(1);
    }
}

// 6. Watchpoint (Hardware breakpoint on data)
void setup_watchpoint(void *addr) {
    // Configure DWT (Data Watchpoint and Trace)
    // ARM Cortex-M specific
    DWT->COMP0 = (uint32_t)addr;
    DWT->MASK0 = 0;
    DWT->FUNCTION0 = 0x00000005;  // Read/Write watchpoint
}

// 7. Performance Profiling
uint32_t profile_start_time;

void profile_start(void) {
    profile_start_time = get_system_tick();
}

void profile_end(const char *label) {
    uint32_t elapsed = get_system_tick() - profile_start_time;
    printf("%s took %lu us\n", label, elapsed);
}

// Usage
profile_start();
complex_function();
profile_end("complex_function");

// 8. Error Logging
typedef struct {
    uint32_t timestamp;
    uint8_t error_code;
    uint16_t line_number;
    char file_name[32];
} ErrorLog;

#define MAX_ERROR_LOGS 10
ErrorLog error_log_buffer[MAX_ERROR_LOGS];
uint8_t error_log_index = 0;

void log_error(uint8_t code, const char *file, uint16_t line) {
    ErrorLog *log = &error_log_buffer[error_log_index];
    log->timestamp = get_system_time();
    log->error_code = code;
    log->line_number = line;
    strncpy(log->file_name, file, sizeof(log->file_name) - 1);
    
    error_log_index = (error_log_index + 1) % MAX_ERROR_LOGS;
}

#define LOG_ERROR(code) log_error(code, __FILE__, __LINE__)

// 9. State Machine Debugging
typedef enum {
    STATE_IDLE,
    STATE_RUNNING,
    STATE_ERROR
} State;

const char *state_names[] = {
    "IDLE",
    "RUNNING",
    "ERROR"
};

void set_state(State new_state) {
    static State current_state = STATE_IDLE;
    
    printf("State transition: %s -> %s\n", 
           state_names[current_state], 
           state_names[new_state]);
    
    current_state = new_state;
}
```

---

## 💻 CODING CHALLENGES

### Q19: Write a function to reverse bits of a 32-bit integer

**Answer:**
```c
// Method 1: Bit-by-bit reversal
uint32_t reverse_bits_v1(uint32_t n) {
    uint32_t result = 0;
    
    for (int i = 0; i < 32; i++) {
        result <<= 1;              // Shift result left
        result |= (n & 1);         // Add LSB of n
        n >>= 1;                   // Shift n right
    }
    
    return result;
}

// Method 2: Swap and merge (faster)
uint32_t reverse_bits_v2(uint32_t n) {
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

// Method 3: Lookup table (fastest for repeated calls)
uint8_t reverse_byte_table[256];

void init_reverse_table(void) {
    for (int i = 0; i < 256; i++) {
        uint8_t reversed = 0;
        for (int j = 0; j < 8; j++) {
            reversed <<= 1;
            reversed |= (i >> j) & 1;
        }
        reverse_byte_table[i] = reversed;
    }
}

uint32_t reverse_bits_v3(uint32_t n) {
    return (reverse_byte_table[n & 0xFF] << 24) |
           (reverse_byte_table[(n >> 8) & 0xFF] << 16) |
           (reverse_byte_table[(n >> 16) & 0xFF] << 8) |
           (reverse_byte_table[(n >> 24) & 0xFF]);
}

// Test
int main() {
    uint32_t n = 0x12345678;
    printf("Original:  0x%08X\n", n);
    printf("Reversed:  0x%08X\n", reverse_bits_v1(n));
    printf("Reversed:  0x%08X\n", reverse_bits_v2(n));
    
    init_reverse_table();
    printf("Reversed:  0x%08X\n", reverse_bits_v3(n));
    
    return 0;
}
```

---

### Q20: Implement a function to count set bits (1s) in an integer

**Answer:**
```c
// Method 1: Loop through each bit
int count_set_bits_v1(uint32_t n) {
    int count = 0;
    while (n) {
        count += n & 1;
        n >>= 1;
    }
    return count;
}

// Method 2: Brian Kernighan's Algorithm (faster)
int count_set_bits_v2(uint32_t n) {
    int count = 0;
    while (n) {
        n &= (n - 1);  // Clear rightmost set bit
        count++;
    }
    return count;
}

// Method 3: Lookup table
uint8_t bit_count_table[256];

void init_bit_count_table(void) {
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

// Method 4: Built-in function (GCC)
int count_set_bits_v4(uint32_t n) {
    return __builtin_popcount(n);
}

// Method 5: Parallel counting (very fast)
int count_set_bits_v5(uint32_t n) {
    n = n - ((n >> 1) & 0x55555555);
    n = (n & 0x33333333) + ((n >> 2) & 0x33333333);
    n = (n + (n >> 4)) & 0x0F0F0F0F;
    n = n + (n >> 8);
    n = n + (n >> 16);
    return n & 0x3F;
}
```

---

## 🎯 BEHAVIORAL QUESTIONS

### Q21: "Tell me about a challenging bug you fixed"

**STAR Method Answer:**

**Situation:**
"In my previous project, we were developing a data logger that would collect sensor data every second and store it to an SD card. After running for about 2-3 hours, the system would hang randomly."

**Task:**
"I was tasked with identifying and fixing this intermittent issue that was blocking our product release."

**Action:**
"I approached this systematically:

1. **Reproduced the issue** - Set up continuous logging and confirmed the hang after 2-3 hours
2. **Added debug logging** - Inserted timestamps and state information before the hang
3. **Analyzed the pattern** - Noticed the hang always occurred during SD card write operations
4. **Reviewed the code** - Found that we were using malloc() in an ISR to allocate buffer space
5. **Identified the root cause** - Memory fragmentation after hours of malloc/free cycles was causing allocation failures
6. **Implemented the fix**:
   - Replaced dynamic allocation with a static circular buffer
   - Pre-allocated all memory at startup
   - Implemented proper error handling for SD card operations

7. **Tested thoroughly** - Ran the system for 72 hours continuously without issues"

**Result:**
"The system became stable and ran for weeks without hanging. We also improved performance by 15% due to eliminating malloc overhead. This experience taught me the importance of avoiding dynamic memory allocation in embedded systems and the value of systematic debugging."

---

### Q22: "How do you stay updated with embedded systems technology?"

**Answer:**
"I actively stay updated through multiple channels:

1. **Technical Resources:**
   - Follow embedded.com and EEWeb blogs
   - Read ARM Cortex-M documentation and application notes
   - Study datasheets of new microcontrollers

2. **Hands-on Learning:**
   - Work on personal projects (currently building an IoT weather station)
   - Experiment with new development boards (STM32, ESP32, Nordic nRF)
   - Contribute to open-source embedded projects on GitHub

3. **Community Engagement:**
   - Active on Stack Overflow (embedded tag)
   - Participate in embedded systems forums
   - Attend local maker meetups

4. **Formal Learning:**
   - Completed online courses on RTOS and embedded Linux
   - Currently learning about BLE and wireless protocols
   - Reading 'Making Embedded Systems' by Elecia White

5. **Industry Trends:**
   - Follow semiconductor companies (ST, NXP, Microchip)
   - Read about IoT, edge computing, and AI on embedded devices
   - Keep up with new communication protocols (Matter, Thread)"

---

## 📚 QUICK REFERENCE

### Important Concepts to Remember:

**Memory Sections:**
- `.text` - Code (Flash/ROM)
- `.data` - Initialized global/static variables (RAM, initialized from Flash)
- `.bss` - Uninitialized global/static variables (RAM, zero-initialized)
- `.heap` - Dynamic memory (malloc)
- `.stack` - Function calls, local variables

**Bit Manipulation Tricks:**
```c
// Set bit
x |= (1 << n)

// Clear bit
x &= ~(1 << n)

// Toggle bit
x ^= (1 << n)

// Check bit
if (x & (1 << n))

// Clear rightmost set bit
x &= (x - 1)

// Get rightmost set bit
x & (-x)

// Check if power of 2
(x != 0) && ((x & (x - 1)) == 0)
```

**Common Mistakes to Avoid:**
1. Not using `volatile` for hardware registers
2. Integer overflow in calculations
3. Forgetting to clear interrupt flags
4. Not checking return values
5. Using `float` unnecessarily (slow on many MCUs)
6. Not considering endianness
7. Stack overflow from large local arrays
8. Watchdog not being refreshed

---

## 🎓 FINAL TIPS

### Before the Interview:
- Review your resume projects thoroughly
- Practice explaining technical concepts simply
- Prepare questions about the role and company
- Test your setup (camera, mic, internet)

### During the Interview:
- Think out loud while solving problems
- Ask clarifying questions
- Admit when you don't know something
- Show enthusiasm for embedded systems
- Discuss trade-offs in your solutions

### Common Interview Topics:
1. ✅ Pointers and memory management
2. ✅ Bit manipulation
3. ✅ Interrupts and ISRs
4. ✅ Communication protocols (I2C, SPI, UART)
5. ✅ RTOS concepts
6. ✅ Debugging techniques
7. ✅ Data structures (linked list, circular buffer)
8. ✅ Low-power design
9. ✅ Real-time constraints
10. ✅ Hardware-software interaction

---

## 🚀 YOU'RE READY!

With 2.5 years of experience and this preparation, you have a strong foundation. Remember:
- **Be confident** in your experience
- **Be honest** about what you don't know
- **Be curious** and ask good questions
- **Be practical** - relate answers to real projects

**Good luck with your interview! 💪**

---

*Last Updated: April 7, 2026*
*Prepared for Embedded C Engineer with 2.5 years experience*