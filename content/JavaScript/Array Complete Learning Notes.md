# JavaScript Arrays 

## 1. What is an Array in JavaScript?

An **array** in JavaScript is a special type of variable that allows us to store multiple values in a single variable.

Instead of creating separate variables for every value, we can store all values together in an array.

### Example: Without an Array

```
let num1 = 10;
let num2 = 20;
let num3 = 30;
let num4 = 40;
let num5 = 50;
```

### Example: Using an Array

```
let numbers = [10, 20, 30, 40, 50];

console.log(numbers);
```

**Output:**

```
[10, 20, 30, 40, 50]
```

### Important Points About Arrays

1. An array can store multiple values.
    
2. Array indexing starts from `0`.
    
3. Arrays can store different types of data.
    
4. Arrays are dynamic, which means their size can increase or decrease.
    
5. JavaScript arrays are mutable, which means we can modify their elements.
    

---

## 2. Understanding Array Indexing

Consider the following array:

```
let fruits = ["Apple", "Mango", "Banana", "Orange", "Grapes"];
```

|Index|Value|
|---|---|
|0|Apple|
|1|Mango|
|2|Banana|
|3|Orange|
|4|Grapes|

### Accessing Array Elements

```
console.log(fruits[0]); // Apple
console.log(fruits[2]); // Banana
console.log(fruits[4]); // Grapes
```

### Finding the Total Number of Elements

```
console.log(fruits.length);
```

**Output:** `5`

---

# 3. Important Array Functions in JavaScript

## A. Adding and Removing Elements

### 1. push() – Add an Element at the End

```
let numbers = [10, 20, 30];

numbers.push(40);

console.log(numbers);
```

**Output:**

```
[10, 20, 30, 40]
```

### 2. pop() – Remove the Last Element

```
let numbers = [10, 20, 30, 40];

numbers.pop();

console.log(numbers);
```

**Output:**

```
[10, 20, 30]
```

### 3. unshift() – Add an Element at the Beginning

```
let numbers = [20, 30, 40];

numbers.unshift(10);

console.log(numbers);
```

**Output:**

```
[10, 20, 30, 40]
```

### 4. shift() – Remove the First Element

```
let numbers = [10, 20, 30, 40];

numbers.shift();

console.log(numbers);
```

**Output:**

```
[20, 30, 40]
```

---

## B. Searching and Checking Elements

### 5. indexOf() – Find the Index of an Element

```
let numbers = [10, 20, 30, 40];

console.log(numbers.indexOf(30));
```

**Output:** `2`

If the element does not exist, it returns `-1`.

### 6. includes() – Check Whether an Element Exists

```
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits.includes("Mango"));
```

**Output:** `true`

### 7. find() – Find the First Element That Satisfies a Condition

```
let numbers = [10, 15, 20, 25, 30];

let result = numbers.find(num => num > 20);

console.log(result);
```

**Output:** `25`

### 8. filter() – Get All Elements That Satisfy a Condition

```
let numbers = [10, 15, 20, 25, 30];

let result = numbers.filter(num => num > 20);

console.log(result);
```

**Output:**

```
[25, 30]
```

---

## C. Performing Operations on Array Elements

### 9. map() – Create a New Array by Modifying Every Element

```
let numbers = [1, 2, 3, 4, 5];

let result = numbers.map(num => num * 2);

console.log(result);
```

**Output:**

```
[2, 4, 6, 8, 10]
```

### 10. forEach() – Perform an Operation on Every Element

```
let numbers = [10, 20, 30, 40];

numbers.forEach(num => {
    console.log(num);
});
```

**Output:**

```
10
20
30
40
```

### 11. reduce() – Calculate a Single Value from an Array

Example: Calculate the sum of all elements.

```
let numbers = [10, 20, 30, 40];

let sum = numbers.reduce((total, num) => total + num, 0);

console.log(sum);
```

**Output:** `100`

---

## D. Sorting and Converting Arrays

### 12. sort() – Sort Array Elements

```
let numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);
```

**Output:**

```
[10, 20, 30, 40]
```

### 13. reverse() – Reverse the Array

```
let numbers = [10, 20, 30, 40];

numbers.reverse();

console.log(numbers);
```

**Output:**

```
[40, 30, 20, 10]
```

### 14. join() – Convert Array Elements into a String

```
let fruits = ["Apple", "Mango", "Banana"];

console.log(fruits.join(", "));
```

**Output:**

```
Apple, Mango, Banana
```

### 15. slice() – Extract a Portion of an Array

```
let numbers = [10, 20, 30, 40, 50];

let result = numbers.slice(1, 4);

console.log(result);
```

**Output:**

```
[20, 30, 40]
```

### 16. splice() – Add or Remove Elements from an Array

```
let numbers = [10, 20, 30, 40];

numbers.splice(1, 2);

console.log(numbers);
```

**Output:**

```
[10, 40]
```

Here:

- `1` represents the starting index.
    
- `2` represents the number of elements to remove.
    

---

# 4. Difference Between Important Array Functions

|Function|Purpose|Returns|
|---|---|---|
|push()|Add at the end|New length|
|pop()|Remove last element|Removed element|
|unshift()|Add at beginning|New length|
|shift()|Remove first element|Removed element|
|map()|Transform elements|New array|
|filter()|Filter elements|New array|
|find()|Find first matching element|Element or undefined|
|forEach()|Execute operation on each element|undefined|
|reduce()|Calculate a single result|Single value|
|sort()|Sort elements|Sorted array|
|reverse()|Reverse elements|Reversed array|
|slice()|Extract elements|New array|
|splice()|Add/remove elements|Removed elements|

**Important Note:**

- `map()` and `filter()` do not modify the original array.
    
- `sort()`, `reverse()`, and `splice()` modify the original array.
    
- `slice()` does not modify the original array.
    
- `forEach()` does not create a new array.
    

---

# 5. Practical Scenario-Based Questions on JavaScript Arrays

The following questions are designed to improve programming logic and practical understanding of JavaScript array functions.

## Question 1: Student Marks Analysis System

**Difficulty Level:** Beginner

### Scenario

A teacher wants to analyze the marks of 15 students in a class. You are required to create an array containing the marks of 15 students and perform the following operations.

### Given Array

```
let marks = [
    45, 78, 89, 32, 56,
    91, 67, 28, 84, 73,
    95, 40, 62, 88, 51
];
```

### Perform the Following Operations

1. Print all the marks using `forEach()`.
    
2. Print only the students who scored more than 60 marks using `filter()`.
    
3. Print all students who scored less than 40 marks.
    
4. Find the highest marks using `Math.max()` and the spread operator.
    
5. Find the lowest marks using `Math.min()` and the spread operator.
    
6. Calculate the total marks of all students using `reduce()`.
    
7. Calculate the average marks of the class.
    
8. Sort the marks in ascending order.
    
9. Create a new array containing 5 bonus marks added to every student's marks using `map()`.
    

**Learning Outcome:** Students will understand how to use `map()`, `filter()`, `forEach()`, `reduce()`, and `sort()` in a practical situation.

---

## Question 2: Number Classification and Analysis System

**Difficulty Level:** Intermediate

### Scenario

You are developing a number analysis application. Create an array containing 20 different integer values and perform different operations to classify the numbers.

### Given Array

```
let numbers = [
    12, 7, 19, 20, 25,
    31, 40, 43, 50, 17,
    22, 29, 33, 11, 60,
    71, 80, 91, 97, 100
];
```

### Perform the Following Operations

1. Print all the elements of the array.
    
2. Print only the even numbers using `filter()`.
    
3. Print only the odd numbers using `filter()`.
    
4. Print only the prime numbers using `filter()`.
    
5. Print all numbers greater than 50.
    
6. Print all numbers divisible by both 3 and 5.
    
7. Find the sum of all even numbers.
    
8. Find the sum of all odd numbers.
    
9. Find the largest prime number from the array.
    
10. Create a new array containing the square of every number using `map()`.
    
11. Sort all numbers in descending order.
    
12. Count how many prime numbers are present in the array.
    

### Important Hint: Prime Number Logic

A prime number is a number that is divisible only by 1 and itself.

**Examples:**

- Prime numbers: 2, 3, 5, 7, 11, 13, 17
    
- Not prime: 4, 6, 8, 9, 10, 12
    

Remember that `1` is not a prime number.

**Learning Outcome:** Students will develop logical thinking and learn to combine array functions with conditions, loops, and mathematical operations.

---

## Question 3: Online Shopping Cart Management System

**Difficulty Level:** Advanced

### Scenario

You are developing a shopping cart application for an e-commerce website. The shopping cart contains multiple products, and you need to perform different operations on the products and their prices.

### Given Array

```
let prices = [
    499, 1200, 799, 2500, 150,
    999, 1800, 350, 2200, 650,
    3000, 450, 1100, 750, 2000
];
```

### Perform the Following Operations

1. Display all product prices.
    
2. Display products having prices greater than ₹1000.
    
3. Display products having prices less than ₹500.
    
4. Apply a 10% discount to every product using `map()`.
    
5. Find the total price of all products using `reduce()`.
    
6. Find the most expensive product.
    
7. Find the cheapest product.
    
8. Sort all product prices in ascending order.
    
9. Find how many products cost more than ₹1000.
    
10. Check whether any product costs exactly ₹2500 using `includes()`.
    
11. Find the first product whose price is greater than ₹2000 using `find()`.
    
12. Calculate the final shopping cart amount after applying a 10% discount to all products.
    

**Learning Outcome:** Students will understand how array functions are used in real-world applications such as shopping carts, product filtering, discounts, and price calculations.

---

# 6. Additional Practice: Mini Challenges

Try solving these questions independently without looking at the solutions.

|No.|Challenge|
|---|---|
|1|Create an array of 10 numbers and print numbers divisible by 5.|
|2|Create an array of 15 numbers and count positive and negative numbers.|
|3|Create an array of 20 numbers and print numbers between 30 and 70.|
|4|Find the second-largest number in an array.|
|5|Remove duplicate elements from an array.|
|6|Find the sum of all numbers present at even indexes.|
|7|Create an array of 10 names and print names having more than 5 characters.|
|8|Find the frequency of a particular number in an array.|

---

# 7. Important Tips for Students

1. Always remember that array indexing starts from `0`.
    
2. Use `length` to find the total number of elements.
    
3. Use `forEach()` when you want to perform an operation on every element.
    
4. Use `filter()` when you want to extract elements based on a condition.
    
5. Use `map()` when you want to create a modified array.
    
6. Use `reduce()` when you want to calculate a single result, such as sum or product.
    
7. Use `find()` when you need the first matching element.
    
8. Practice combining array functions with `if-else`, loops, and mathematical operations.
    

---

# 8. Final Learning Advice

Do not just memorize array functions. Understand where and why each function is used.

Try to solve all three scenario-based questions by writing the JavaScript code yourself.

**Focus on developing your logic first and then choose the appropriate array function to implement the solution.**

**Happy Learning and Happy Coding!**