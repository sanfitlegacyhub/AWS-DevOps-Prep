# 🎯 C++ Basics Interview Questions
## Essential C++ Fundamentals for Technical Interviews

---

## 📋 Table of Contents
1. [Basic Syntax & Data Types](#basic-syntax--data-types)
2. [Operators & Expressions](#operators--expressions)
3. [Control Flow](#control-flow)
4. [Functions](#functions)
5. [Pointers & References](#pointers--references)
6. [Arrays & Strings](#arrays--strings)
7. [Structures & Classes](#structures--classes)
8. [Memory Management](#memory-management)
9. [Input/Output](#inputoutput)
10. [Common Coding Questions](#common-coding-questions)

---

## 🔤 BASIC SYNTAX & DATA TYPES

### Q1: What are the basic data types in C++?

**Answer:**

| Type | Size | Range | Example |
|------|------|-------|---------|
| `char` | 1 byte | -128 to 127 | `char c = 'A';` |
| `int` | 4 bytes | -2³¹ to 2³¹-1 | `int x = 42;` |
| `float` | 4 bytes | ±3.4e±38 | `float f = 3.14f;` |
| `double` | 8 bytes | ±1.7e±308 | `double d = 3.14159;` |
| `bool` | 1 byte | true/false | `bool flag = true;` |

```cpp
// Integer types
short s = 100;           // 2 bytes
int i = 1000;            // 4 bytes
long l = 100000L;        // 4/8 bytes
long long ll = 1000000LL; // 8 bytes

// Unsigned variants
unsigned int ui = 42u;
unsigned char uc = 255;

// Modifiers
signed int si = -42;
unsigned int ui = 42;

// Size verification
cout << "Size of int: " << sizeof(int) << " bytes\n";
```

---

### Q2: What is the difference between `int` and `unsigned int`?

**Answer:**

```cpp
// signed int (default)
int x = -42;              // Can store negative values
// Range: -2,147,483,648 to 2,147,483,647

// unsigned int
unsigned int y = 42;      // Only positive values
// Range: 0 to 4,294,967,295

// Example
int a = -1;
unsigned int b = -1;      // Wraps around to 4,294,967,295

cout << "a = " << a << endl;  // -1
cout << "b = " << b << endl;  // 4294967295
```

---

### Q3: What are type modifiers in C++?

**Answer:**

```cpp
// Size modifiers
short int si;        // 2 bytes
long int li;         // 4/8 bytes
long long int lli;   // 8 bytes

// Sign modifiers
signed int s;        // Can be negative
unsigned int u;      // Only positive

// Combinations
unsigned long long ull;
signed short ss;

// const modifier
const int MAX = 100;  // Cannot be changed
// MAX = 200;         // ERROR!

// volatile (for hardware registers)
volatile int* reg = (int*)0x40000000;
```

---

## ➕ OPERATORS & EXPRESSIONS

### Q4: Explain all types of operators in C++.

**Answer:**

### **1. Arithmetic Operators**
```cpp
int a = 10, b = 3;
cout << a + b;   // 13 (Addition)
cout << a - b;   // 7  (Subtraction)
cout << a * b;   // 30 (Multiplication)
cout << a / b;   // 3  (Division - integer)
cout << a % b;   // 1  (Modulus - remainder)
```

### **2. Relational Operators**
```cpp
int x = 5, y = 10;
x == y;  // false (Equal to)
x != y;  // true  (Not equal)
x > y;   // false (Greater than)
x < y;   // true  (Less than)
x >= y;  // false (Greater or equal)
x <= y;  // true  (Less or equal)
```

### **3. Logical Operators**
```cpp
bool a = true, b = false;
a && b;  // false (AND)
a || b;  // true  (OR)
!a;      // false (NOT)

// Short-circuit evaluation
if (ptr != nullptr && ptr->value > 0) {
    // ptr is checked first
}
```

### **4. Bitwise Operators**
```cpp
int a = 5;   // 0101
int b = 3;   // 0011

a & b;   // 1    (0001) AND
a | b;   // 7    (0111) OR
a ^ b;   // 6    (0110) XOR
~a;      // -6   (1010) NOT
a << 1;  // 10   (1010) Left shift
a >> 1;  // 2    (0010) Right shift
```

### **5. Assignment Operators**
```cpp
int x = 10;
x += 5;   // x = x + 5  (15)
x -= 3;   // x = x - 3  (12)
x *= 2;   // x = x * 2  (24)
x /= 4;   // x = x / 4  (6)
x %= 5;   // x = x % 5  (1)
x &= 3;   // x = x & 3
x |= 2;   // x = x | 2
```

### **6. Increment/Decrement**
```cpp
int x = 5;
x++;      // Post-increment: use then increment (x = 6)
++x;      // Pre-increment: increment then use (x = 7)
x--;      // Post-decrement: use then decrement (x = 6)
--x;      // Pre-decrement: decrement then use (x = 5)

// Example
int a = 5;
int b = a++;  // b = 5, a = 6
int c = ++a;  // c = 7, a = 7
```

---

### Q5: What is operator precedence?

**Answer:**

```cpp
// Precedence (High to Low)
int result;

// 1. Parentheses ()
result = (2 + 3) * 4;  // 20

// 2. Unary: ++, --, !, ~
result = !false;       // true

// 3. Multiplicative: *, /, %
result = 2 + 3 * 4;    // 14 (not 20)

// 4. Additive: +, -
result = 10 - 5 + 2;   // 7

// 5. Shift: <<, >>
result = 1 << 2 + 1;   // 8 (not 6)

// 6. Relational: <, >, <=, >=
bool b = 5 > 3 == true; // true

// 7. Equality: ==, !=
bool c = 5 == 5 && 3 < 4; // true

// 8. Bitwise: &, ^, |
result = 5 | 3 & 1;    // 5

// 9. Logical: &&, ||
bool d = true || false && false; // true

// 10. Assignment: =, +=, -=
int x = 5;
x += 3 * 2;  // x = 11
```

---

## 🔄 CONTROL FLOW

### Q6: Explain all control flow statements.

**Answer:**

### **1. if-else**
```cpp
int x = 10;

if (x > 0) {
    cout << "Positive";
} else if (x < 0) {
    cout << "Negative";
} else {
    cout << "Zero";
}

// Ternary operator
int max = (a > b) ? a : b;
```

### **2. switch-case**
```cpp
int day = 3;

switch (day) {
    case 1:
        cout << "Monday";
        break;
    case 2:
        cout << "Tuesday";
        break;
    case 3:
        cout << "Wednesday";
        break;
    default:
        cout << "Invalid day";
}

// Without break (fall-through)
switch (grade) {
    case 'A':
    case 'B':
        cout << "Pass";
        break;
    case 'F':
        cout << "Fail";
        break;
}
```

### **3. for loop**
```cpp
// Standard for loop
for (int i = 0; i < 10; i++) {
    cout << i << " ";
}

// Multiple variables
for (int i = 0, j = 10; i < j; i++, j--) {
    cout << i << " " << j << endl;
}

// Infinite loop
for (;;) {
    // Loop forever
    break;  // Exit condition
}
```

### **4. while loop**
```cpp
int i = 0;
while (i < 10) {
    cout << i << " ";
    i++;
}

// Infinite loop
while (true) {
    // Loop forever
    if (condition) break;
}
```

### **5. do-while loop**
```cpp
int i = 0;
do {
    cout << i << " ";
    i++;
} while (i < 10);

// Executes at least once
int x = 10;
do {
    cout << "Executed once";
} while (x < 5);  // Still executes once
```

### **6. break and continue**
```cpp
// break - exit loop
for (int i = 0; i < 10; i++) {
    if (i == 5) break;  // Exit at 5
    cout << i;
}

// continue - skip iteration
for (int i = 0; i < 10; i++) {
    if (i % 2 == 0) continue;  // Skip even
    cout << i;  // Print odd only
}
```

---

## 📦 FUNCTIONS

### Q7: What are functions in C++?

**Answer:**

```cpp
// Function declaration (prototype)
int add(int a, int b);

// Function definition
int add(int a, int b) {
    return a + b;
}

// Function call
int result = add(5, 3);  // 8

// Void function (no return)
void print_message() {
    cout << "Hello World";
}

// Multiple parameters
int calculate(int a, int b, char op) {
    switch (op) {
        case '+': return a + b;
        case '-': return a - b;
        case '*': return a * b;
        case '/': return a / b;
        default: return 0;
    }
}
```

---

### Q8: What is function overloading?

**Answer:**

```cpp
// Same function name, different parameters
int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}

// Usage
cout << add(5, 3);           // Calls int version
cout << add(5.5, 3.2);       // Calls double version
cout << add(1, 2, 3);        // Calls 3-parameter version

// Cannot overload by return type only
// int func();
// double func();  // ERROR!
```

---

### Q9: What are default arguments?

**Answer:**

```cpp
// Default arguments (right to left)
void print(int x, int y = 10, int z = 20) {
    cout << x << " " << y << " " << z;
}

// Usage
print(5);           // 5 10 20
print(5, 15);       // 5 15 20
print(5, 15, 25);   // 5 15 25

// Rules
void func(int a = 1, int b, int c = 3);  // ERROR!
void func(int a, int b = 2, int c = 3);  // OK

// In declaration only
void display(int x = 10);  // Declaration
void display(int x) {      // Definition
    cout << x;
}
```

---

### Q10: What is inline function?

**Answer:**

```cpp
// Inline function - compiler replaces call with code
inline int square(int x) {
    return x * x;
}

// Usage
int result = square(5);  // Replaced with: int result = 5 * 5;

// Benefits
// ✅ No function call overhead
// ✅ Faster execution
// ❌ Increases code size

// When to use
// ✅ Small functions (1-3 lines)
// ✅ Frequently called
// ❌ Large functions
// ❌ Recursive functions

// Compiler may ignore inline
inline void large_function() {
    // 100 lines of code
    // Compiler may not inline
}
```

---

## 👉 POINTERS & REFERENCES

### Q11: What are pointers?

**Answer:**

```cpp
// Pointer - stores memory address
int x = 10;
int* ptr = &x;  // ptr stores address of x

cout << x;      // 10 (value)
cout << &x;     // 0x7fff... (address)
cout << ptr;    // 0x7fff... (address stored in ptr)
cout << *ptr;   // 10 (value at address)

// Pointer operations
*ptr = 20;      // Change value at address
cout << x;      // 20 (x is changed)

// NULL pointer
int* p = nullptr;  // C++11
int* q = NULL;     // C style
int* r = 0;        // Old style

// Pointer arithmetic
int arr[5] = {1, 2, 3, 4, 5};
int* p = arr;
cout << *p;      // 1
cout << *(p+1);  // 2
cout << *(p+2);  // 3
```

---

### Q12: What are references?

**Answer:**

```cpp
// Reference - alias to variable
int x = 10;
int& ref = x;  // ref is another name for x

ref = 20;      // Changes x
cout << x;     // 20

// Differences: Pointer vs Reference
int* ptr = &x;  // Pointer
int& ref = x;   // Reference

*ptr = 30;      // Explicit dereference
ref = 40;       // Implicit dereference

ptr = nullptr;  // Can be NULL
// ref = nullptr;  // ERROR - cannot be NULL

// Function parameters
void swap_ptr(int* a, int* b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

void swap_ref(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}

// Usage
int x = 5, y = 10;
swap_ptr(&x, &y);  // Pass addresses
swap_ref(x, y);    // Pass variables directly
```

---

### Q13: What is a pointer to pointer?

**Answer:**

```cpp
int x = 10;
int* ptr = &x;      // Pointer to int
int** pptr = &ptr;  // Pointer to pointer

cout << x;          // 10
cout << *ptr;       // 10
cout << **pptr;     // 10

// Modify through double pointer
**pptr = 20;
cout << x;          // 20

// Use case: Dynamic 2D array
int** matrix = new int*[3];  // 3 rows
for (int i = 0; i < 3; i++) {
    matrix[i] = new int[4];  // 4 columns
}

// Access
matrix[0][0] = 1;
matrix[1][2] = 5;

// Cleanup
for (int i = 0; i < 3; i++) {
    delete[] matrix[i];
}
delete[] matrix;
```

---

## 📊 ARRAYS & STRINGS

### Q14: What are arrays in C++?

**Answer:**

```cpp
// Array declaration
int arr[5];                    // Uninitialized
int arr[5] = {1, 2, 3, 4, 5}; // Initialized
int arr[] = {1, 2, 3};         // Size inferred (3)
int arr[5] = {1, 2};           // Rest are 0

// Access elements
arr[0] = 10;
cout << arr[2];  // 3

// Array size
int size = sizeof(arr) / sizeof(arr[0]);

// 2D Array
int matrix[3][4] = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12}
};

cout << matrix[1][2];  // 7

// Array and pointer
int arr[5] = {1, 2, 3, 4, 5};
int* ptr = arr;  // arr decays to pointer
cout << *ptr;    // 1
cout << *(ptr+2); // 3
```

---

### Q15: What are strings in C++?

**Answer:**

```cpp
// C-style string (char array)
char str1[] = "Hello";
char str2[10] = "World";

// C++ string (std::string)
#include <string>
string str = "Hello World";

// String operations
str.length();        // 11
str.size();          // 11
str[0];              // 'H'
str.at(1);           // 'e' (with bounds check)
str.substr(0, 5);    // "Hello"
str.find("World");   // 6
str.append(" C++");  // "Hello World C++"
str += " 2024";      // Concatenation

// String comparison
string s1 = "abc";
string s2 = "xyz";
if (s1 == s2) { }    // Equal
if (s1 < s2) { }     // Lexicographic

// C-string functions
#include <cstring>
char s1[20] = "Hello";
char s2[20] = "World";

strlen(s1);          // 5
strcpy(s1, s2);      // Copy
strcat(s1, s2);      // Concatenate
strcmp(s1, s2);      // Compare (0 if equal)
```

---

## 🏗️ STRUCTURES & CLASSES

### Q16: What is a structure?

**Answer:**

```cpp
// Structure definition
struct Student {
    int id;
    char name[50];
    float marks;
};

// Create structure variable
Student s1;
s1.id = 101;
strcpy(s1.name, "John");
s1.marks = 85.5;

// Initialize at declaration
Student s2 = {102, "Alice", 90.0};

// Array of structures
Student students[3] = {
    {101, "John", 85.5},
    {102, "Alice", 90.0},
    {103, "Bob", 78.5}
};

// Pointer to structure
Student* ptr = &s1;
ptr->id = 104;  // Arrow operator
(*ptr).marks = 88.0;  // Dot operator

// Nested structure
struct Address {
    char city[50];
    int pincode;
};

struct Person {
    char name[50];
    Address addr;
};

Person p;
strcpy(p.addr.city, "Mumbai");
```

---

### Q17: What is the difference between struct and class?

**Answer:**

```cpp
// STRUCT - members public by default
struct Point {
    int x, y;  // public
    void print() { cout << x << " " << y; }
};

// CLASS - members private by default
class Rectangle {
    int width, height;  // private
public:
    void set(int w, int h) {
        width = w;
        height = h;
    }
    int area() { return width * height; }
};

// Usage
Point p;
p.x = 10;  // OK - public

Rectangle r;
// r.width = 10;  // ERROR - private
r.set(10, 20);    // OK - public method
```

---

## 💾 MEMORY MANAGEMENT

### Q18: What is dynamic memory allocation?

**Answer:**

```cpp
// new operator - allocates memory
int* ptr = new int;        // Single int
*ptr = 42;
delete ptr;                // Free memory

// Array allocation
int* arr = new int[10];    // Array of 10 ints
arr[0] = 1;
delete[] arr;              // Free array

// 2D array
int** matrix = new int*[3];
for (int i = 0; i < 3; i++) {
    matrix[i] = new int[4];
}

// Cleanup
for (int i = 0; i < 3; i++) {
    delete[] matrix[i];
}
delete[] matrix;

// Memory leak example
void leak() {
    int* ptr = new int[100];
    // Forgot to delete!
}  // Memory leaked

// Correct way
void no_leak() {
    int* ptr = new int[100];
    // Use ptr
    delete[] ptr;  // Free memory
}
```

---

## 📥 INPUT/OUTPUT

### Q19: How to perform input/output in C++?

**Answer:**

```cpp
#include <iostream>
using namespace std;

// Output
cout << "Hello World" << endl;
cout << "Value: " << 42 << endl;

// Input
int x;
cin >> x;

// Multiple inputs
int a, b;
cin >> a >> b;

// String input
string name;
cin >> name;           // Single word
getline(cin, name);    // Full line

// Formatted output
#include <iomanip>
double pi = 3.14159;
cout << fixed << setprecision(2) << pi;  // 3.14
cout << setw(10) << 42;  // "        42"

// File I/O
#include <fstream>

// Write to file
ofstream outfile("data.txt");
outfile << "Hello File" << endl;
outfile.close();

// Read from file
ifstream infile("data.txt");
string line;
while (getline(infile, line)) {
    cout << line << endl;
}
infile.close();
```

---

## 💡 COMMON CODING QUESTIONS

### Q20: Write a program to swap two numbers.

**Answer:**

```cpp
// Method 1: Using temp variable
void swap1(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}

// Method 2: Without temp (arithmetic)
void swap2(int& a, int& b) {
    a = a + b;
    b = a - b;
    a = a - b;
}

// Method 3: XOR
void swap3(int& a, int& b) {
    a = a ^ b;
    b = a ^ b;
    a = a ^ b;
}

// Method 4: STL
#include <algorithm>
std::swap(a, b);
```

---

### Q21: Write a program to find factorial.

**Answer:**

```cpp
// Iterative
int factorial_iter(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}

// Recursive
int factorial_rec(int n) {
    if (n <= 1) return 1;
    return n * factorial_rec(n - 1);
}

// Usage
cout << factorial_iter(5);  // 120
cout << factorial_rec(5);   // 120
```

---

### Q22: Write a program to check prime number.

**Answer:**

```cpp
bool is_prime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    
    for (int i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0)
            return false;
    }
    return true;
}

// Usage
cout << is_prime(17);  // true
cout << is_prime(20);  // false
```

---

### Q23: Write a program to reverse a string.

**Answer:**

```cpp
// Method 1: Using loop
string reverse1(string str) {
    int n = str.length();
    for (int i = 0; i < n/2; i++) {
        swap(str[i], str[n-i-1]);
    }
    return str;
}

// Method 2: Using STL
#include <algorithm>
string reverse2(string str) {
    reverse(str.begin(), str.end());
    return str;
}

// Method 3: Two pointers
string reverse3(string str) {
    int left = 0, right = str.length() - 1;
    while (left < right) {
        swap(str[left++], str[right--]);
    }
    return str;
}
```

---

### Q24: Write a program to find largest element in array.

**Answer:**

```cpp
int find_max(int arr[], int n) {
    int max = arr[0];
    for (int i = 1; i < n; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}

// Using STL
#include <algorithm>
int find_max_stl(int arr[], int n) {
    return *max_element(arr, arr + n);
}

// Usage
int arr[] = {5, 2, 8, 1, 9};
cout << find_max(arr, 5);  // 9
```

---

### Q25: Write a program for Fibonacci series.

**Answer:**

```cpp
// Iterative
void fibonacci_iter(int n) {
    int a = 0, b = 1;
    cout << a << " " << b << " ";
    for (int i = 2; i < n; i++) {
        int c = a + b;
        cout << c << " ";
        a = b;
        b = c;
    }
}

// Recursive
int fibonacci_rec(int n) {
    if (n <= 1) return n;
    return fibonacci_rec(n-1) + fibonacci_rec(n-2);
}

// Print series
void print_fib(int n) {
    for (int i = 0; i < n; i++) {
        cout << fibonacci_rec(i) << " ";
    }
}

// Usage
fibonacci_iter(10);  // 0 1 1 2 3 5 8 13 21 34
```

---

## 📚 Quick Reference

### **Data Types**
- `int`, `float`, `double`, `char`, `bool`
- `short`, `long`, `long long`
- `signed`, `unsigned`

### **Operators**
- Arithmetic: `+`, `-`, `*`, `/`, `%`
- Relational: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Logical: `&&`, `||`, `!`
- Bitwise: `&`, `|`, `^`, `~`, `<<`, `>>`

### **Control Flow**
- `if-else`, `switch-case`
- `for`, `while`, `do-while`
- `break`, `continue`

### **Functions**
- Declaration, Definition, Call
- Overloading, Default arguments
- Inline functions

### **Pointers & References**
- `int* ptr`, `int& ref`
- `nullptr`, pointer arithmetic
- Pointer to pointer

### **Memory**
- `new`, `delete`
- `new[]`, `delete[]`
- Stack vs Heap

---

## ✅ Interview Tips

1. **Understand basics thoroughly** - Don't skip fundamentals
2. **Practice coding** - Write code by hand
3. **Know time/space complexity** - Analyze your solutions
4. **Explain your approach** - Think out loud
5. **Test your code** - Consider edge cases
6. **Ask clarifying questions** - Understand requirements
7. **Optimize gradually** - Start with brute force, then optimize

---

**Master these basics to build a strong C++ foundation! 🚀**