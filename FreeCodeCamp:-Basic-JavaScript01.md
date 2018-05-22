[Basic JavaScript目录](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript)

# Lesson: Comment your JavaScript Code
JavaScirpt的注释有两种

## 单行注释
举例
```
// This is an in-line comment.
```
## 多行注释

举例
/*This is a 
   multi-line commnet*/


# Lesson: Declare JavaScript Variables
## 介绍 

在计算机科学中，数据`data`是非常有意义的。

JavaScript提供七种不同的数据类型`data types`，分别是`undefined`，`null`，`boolean`，`string`，`symbol`，`number`，`object`。

举例来说，计算机能够区别数字number（如12）和字符串string（如`"12"，"dog"，“123 cats”`）。字符串是字符的集合。计算机能够对一个数字进行数学运算，却不能对字符串这样做。

变量`Varibles`,和数学的xy比较类似，能够代表我们想指代的数字。计算机的`Varibles`和数学变量区别就在于前者能够在不同时期储存不同的值values。

## 方法

JavaScript可以在变量前加一个`var`，从而创造或者说声称`declare`一个变量，像这样

```
var ourName;

```

这就创造一个`variable`叫`ourName`。

在JavaScript中，我们用英文分号结束一个语句。

变量`Variable`可以由数字、字母以及`$`或者`_`组成，但不能包含空格和用数字开头。

## 练习
创造一个变量

## 代码

```

// Example
var ourName;

// Define myName below this line
var myName;

```

## 来源
https://www.freecodecamp.org/challenges/declare-javascript-variables

# Lesson: Storing Values with the Assignment  Operator

## 介绍 
在JavaScript，你可以通过赋值运算符（assignment operator）为变量储存值。

## 方法
例如
```
myVariable=5;
```
就是把`Number`的`5`赋值给了`myVariable`.

赋值通常是从右边到左边。

```
myVar=5;
myNum=myVar;
```
`5`被赋值给`myVar`，又通过`myVar`分配给`myNum`

## 练习

把7赋值给a，

把a赋值给b

## 代码
```

// Setup
var a;
var b = 2;

// Only change code below this line
a=7;

b=a;


```

## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/37267657-bb378e86-25fc-11e8-95a1-27a727499d59.png)

## 来源

https://www.freecodecamp.org/challenges/storing-values-with-the-assignment-operator

# Lesson: Initializing Variables with the Assignment Operator

## 介绍 
初始化`initialize`一个变量就是在声称变量的同一行里给一个初始值。

## 方法

`var myVar=0;`

这样，就创造了一个新变量，名称叫`myVar`，分配制度初始值是`0`。

## 练习

定义一个变量`a`，并初始化，值为`9`。

## 代码

```
var a=9;
```

## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/37268429-e9cc5520-2600-11e8-8e81-8c2aec076fa9.png)



## 来源

https://www.freecodecamp.org/challenges/initializing-variables-with-the-assignment-operator

# Lesson: Understanding Uninitialized Variables
# Lesson: Understanding Case Sensitivity in Variables
# Lesson: Add Two Numbers with JavaScript
# Lesson: Subtract One Number from Another with JavaScript
# Lesson: Multiply Two Numbers with JavaScript
# Lesson: Divide One Number by Another with JavaScript
# Lesson: Increment a Number with Javascript
# Lesson: Decrement a Number with Javascript
# Lesson: Create Decimal Numbers with JavaScript
# Lesson: Multiply Two Decimals with JavaScript
# Lesson: Divide one Decimal by Another with JavaScript
# Lesson: Finding a Remainder in Javascript
# Lesson: Assignment with Plus Equals
# Lesson: Assignment with Minus Equals
# Lesson: Assignment with Times Equals
# Lesson: Assignment with Divided by Equals
# Lesson Review: Convert Celsius to Fahrenheit