[Basic JavaScript目录](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript)

主要内容
1.  [Lesson: Comment your JavaScript Code](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-comment-your-javascript-code)
2. [Lesson: Declare JavaScript Variables](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Declare-JavaScript-Variables)
3. [Lesson: Storing Values with the Assignment Operator](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-storing-values-with-the-assignment--operator)
4. [Lesson: Initializing Variables with the Assignment Operator](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Initializing-Variables-with-the-Equal-Operator)
5. [Lesson: Understanding Uninitialized Variables](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Understanding-Uninitialized-Variables)
6. [Lesson: Understanding Case Sensitivity in Variables](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Understanding-Case-Sensitivity-in-Variables)
7. [Lesson: Add Two Numbers with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Add-Two-Numbers-with-JavaScript)
8. [Lesson: Subtract One Number from Another with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Subtract-One-Number-from-Another-with-JavaScript)
9. [Lesson: Multiply Two Numbers with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Multiply-Two-Numbers-with-JavaScript)
10. [Lesson: Divide One Number by Another with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Divide-One-Number-by-Another-with-JavaScript)
11. [Lesson: Increment a Number with Javascript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Increment-a-Number-with-Javascript)
12. [Lesson: Decrement a Number with Javascript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Decrement-a-Number-with-Javascript)
13. [Lesson: Create Decimal Numbers with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Create-Decimal-Numbers-with-JavaScript)
14. [Lesson: Multiply Two Decimals with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Multiply-Two-Decimals-with-JavaScript)
15. [Lesson: Divide one Decimal by Another with JavaScript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Divide-One-Decimal-by-Another-with-JavaScript)
16. [Lesson: Finding a Remainder in Javascript](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Finding-a-Remainder-in-Javascript)
17. [Lesson: Compound Assignment With Augmented Addition](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-compound-assignment-with-augmented-addition) 
18. [Lesson: Compound Assignment With Augmented Subtraction](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-compound-assignment-with-augmented-subtraction) 
19. [Lesson: Compound Assignment With Augmented Multiplication](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-compound-assignment-with-augmented-multiplication)
20. [Lesson: Compound Assignment With Augment Division](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-compound-assignment-with-augment-division)
21. [Lesson Review: Convert Celsius to Fahrenheit](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-Basic-JavaScript01#lesson-Review-Convert-Celsius-to-Fahrenheit)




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

## 介绍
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

## 介绍
`/`作为除号。

# 方法
```
myVar =16/2; // assigned 8

```

## 练习
```

var quotient = 66 / 33;

```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37328080-c084866e-26d3-11e8-82c2-e38d08331a54.png)


## 来源
https://www.freecodecamp.org/challenges/divide-one-number-by-another-with-javascript


# Lesson: Increment a Number with Javascript

## 介绍
使用`++`可自动加1

## 方法
`i++；`相当于`i=i+1;`

## 练习
```
var myVar = 87;
// Only change code below this line
myVar++;
```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37330192-4397fd40-26db-11e8-8c18-e2fb1c96a321.png)


## 来源
https://www.freecodecamp.org/challenges/increment-a-number-with-javascript



# Lesson: Decrement a Number with Javascript
## 介绍
使用`--`可以减去1

## 方法
`i--;`相当于`i=i-1;`

## 练习
```
var myVar = 11;
// Only change code below this line
myVar--;
```
## 浏览器

![image](https://user-images.githubusercontent.com/19257507/37331112-f237a7ae-26dd-11e8-8a4c-4a9de849437e.png)


## 来源
https://www.freecodecamp.org/challenges/decrement-a-number-with-javascript


# Lesson: Create Decimal Numbers with JavaScript
## 介绍
可以用储存小数（decimal numbers）。小数有时被称为浮点数（floating point）.

## 方法
```
var ourDecimal = 5.7;
```

## 练习
```
var myDecimal =6.8;
```


## 浏览器

![image](https://user-images.githubusercontent.com/19257507/37331686-8504a02c-26df-11e8-981b-d0af04d41a8c.png)


## 来源
https://www.freecodecamp.org/challenges/create-decimal-numbers-with-javascript



# Lesson: Multiply Two Decimals with JavaScript
## 介绍
小数相乘

## 练习
```
var product = 2.0 * 2.5;
```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37331935-5519c83c-26e0-11e8-82ee-dd8f43149466.png)


## 来源
https://www.freecodecamp.org/challenges/multiply-two-decimals-with-javascript


# Lesson: Divide one Decimal by Another with JavaScript
## 介绍
小数可以相除。

## 练习
```
var quotient = 4.4 / 2.0;
```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37332223-0720fab4-26e1-11e8-8d3c-e34b4fd2eb12.png)



## 来源
https://www.freecodecamp.org/challenges/divide-one-decimal-by-another-with-javascript



# Lesson: Finding a Remainder in Javascript
## 介绍
求余数的运算符`%`可以两个数相除的余数。

## 方法

比如
```
5 % 2 = 1 because
Math.floor(5 / 2) = 2 (Quotient)
2 * 2 = 4
5 - 4 = 1 (Remainder)
```

## 练习
```
// Only change code below this line

var remainder=11%3;
```

## 浏览器

![image](https://user-images.githubusercontent.com/19257507/37332502-d9b871e6-26e1-11e8-9083-cdbb8fd91872.png)


## 来源
https://www.freecodecamp.org/challenges/finding-a-remainder-in-javascript


# Lesson: Compound Assignment With Augmented Addition 
## 介绍
可以使用`+=`实现变量自加。

## 方法
`myVar+=5;`相当于`myVar=myVar+5;`

## 练习
···

var a = 3;
var b = 17;
var c = 12;

// Only modify code below this line

a +=12;
b +=9;
c +=7;
···

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37332797-ac787964-26e2-11e8-8943-d4dce9c43e5e.png)


## 来源
https://www.freecodecamp.org/challenges/compound-assignment-with-augmented-addition

# Lesson: Compound Assignment With Augmented Subtraction

## 介绍
使用`-=`实现变量自减

## 方法
`myVAR-=5;`相当于`myVar=myVar-5;`

## 练习
```

var a = 11;
var b = 9;
var c = 3;

// Only modify code below this line

a -=6;
b -=15;
c -=1;
```


## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37333049-4f3aefe2-26e3-11e8-93d0-4529ffab75f5.png)


## 来源

https://www.freecodecamp.org/challenges/compound-assignment-with-augmented-subtraction



# Lesson: Compound Assignment With Augmented Multiplication
## 介绍
使用`*=`复合分配符，可以实现变量的自乘

## 方法
`myVar*=5`相当于`myVar=myVar*5`

## 练习
```
var a = 5;
var b = 12;
var c = 4.6;

// Only modify code below this line

a *=5;
b *=3;
c *=10;
```

## 浏览器

![image](https://user-images.githubusercontent.com/19257507/37333776-21ff109c-26e5-11e8-8a88-73a87f70d24a.png)


## 来源
https://www.freecodecamp.org/challenges/compound-assignment-with-augmented-multiplication



# Lesson: Compound Assignment With Augment Division
## 介绍
使用`/=`可以使变量自相除。

## 方法
`myVar/=5`相当于`myVar=myVar/5`

## 练习
```

var a = 48;
var b = 108;
var c = 33;

// Only modify code below this line

a /=12;
b /=4;
c /=11;

```

## 浏览器


![image](https://user-images.githubusercontent.com/19257507/37334126-fc0b958a-26e5-11e8-8e89-b6135a5edfe1.png)



## 来源
https://www.freecodecamp.org/challenges/compound-assignment-with-augmented-division



# Lesson Review: Convert Celsius to Fahrenheit

## 介绍
为测试已经学到的东西，这里有一个小测验——将摄氏度转化为华氏度。

## 方法
华氏度=（摄氏度*9/5）+32

## 练习
```

function convertToF(celsius) {
  var fahrenheit;
  // Only change code below this line
  
  fahrenheit=(celsius*9/5)+32;
  // Only change code above this line
  return fahrenheit;
}

// Change the inputs below to test your code
convertToF(30);

```

## 浏览器
![image](https://user-images.githubusercontent.com/19257507/37334410-c22d50d2-26e6-11e8-926c-ac49d61bb154.png)


## 来源
https://www.freecodecamp.org/challenges/convert-celsius-to-fahrenheit