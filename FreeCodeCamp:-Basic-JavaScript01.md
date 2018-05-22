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

## 介绍 
当JavaScript声称一个变量时，变量有一个初始值，为`undefined`。

如果你对`undefined`变量做数学运算，结果则为`NaN`，意思为`Not a Number`。

如果你用`undefined`变量连接一个字符串，你会得到一个`undefined`的文字字符串。


## 练习
给a赋值5，给b赋值6，给c赋值为"I am a"。


## 赋值前
 代码为
![image](https://user-images.githubusercontent.com/19257507/37268537-7940bd22-2601-11e8-9874-469652707482.png)

浏览器显示
![image](https://user-images.githubusercontent.com/19257507/37268541-7cd9ecb0-2601-11e8-8f75-83469ab120a1.png)

## 赋值后
代码为
```
// Initialize these three variables
var a=5;
var b=10;
var c="I am a";

// Do not change code below this line

a = a + 1;
b = b + 5;
c = c + " String!";

```


## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/37268607-cc179782-2601-11e8-9db1-de9a41654b8b.png)



## 来源

https://www.freecodecamp.org/challenges/understanding-uninitialized-variables

# Lesson: Understanding Case Sensitivity in Variables

## 介绍 
在JavaScript中，所有的变量`variables`和功能名称`functions names`都是大小写敏感的。

变量`MYVAR`不是变量`MyVar`，也不是变量`myvar`。

## 方法
我们使用驼峰命名法`camelCase`。在驼峰命名法中，多单词变量的第一个单词小写，其后的每个单词首字母大写。
举例
```
var someVariable;
var anotherVariableName;
var thisVariableNameIsTooLong;
```

## 练习
使用驼峰命名法修改变量名称。

## 代码
```

// Declarations
var studlyCapVar;
var properCamelCase;
var titleCaseOver;

// Assignments
studlyCapVar = 10;
properCamelCase = "A String";
titleCaseOver = 9000;
```



## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/37269466-62ebf9f2-2605-11e8-920e-09cc54aea2c6.png)


## 来源

https://www.freecodecamp.org/challenges/add-two-numbers-with-javascript

# Lesson: Add Two Numbers with JavaScript

## 介绍

`Number`是JavaScript的信息类型，表示为数字。

通过`+`符号可以实现数字的相加。

## 方法

```
myVar = 5+10; //assigned 15
```

## 练习

```
var sum = 10 + 10;

```
## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/37325782-467fc38c-26ca-11e8-8dc1-5cfc3e66dc69.png)

## 来源
https://www.freecodecamp.org/challenges/add-two-numbers-with-javascript



# Lesson: Subtract One Number from Another with JavaScript

## 介绍
使用`-`可以做数字的减法运算。
 #163 加法运算

## 方法
```
myVar=12-6; //assigned 6
```
 
## 练习
```
var difference = 45 - 33;
```

## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/37326645-0d91846c-26ce-11e8-9bfa-beffb38e5f07.png)


## 来源

https://www.freecodecamp.org/challenges/subtract-one-number-from-another-with-javascript

# Lesson: Multiply Two Numbers with JavaScript

# 介绍
`*` 符号可以让数字相乘。

## 方法
```
myVar =13*13; //assigned 169
```

## 练习
```
var product = 8 * 10;
```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37327548-b8d3385e-26d1-11e8-9240-bec67ec183d0.png)


## 来源
https://www.freecodecamp.org/challenges/multiply-two-numbers-with-javascript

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