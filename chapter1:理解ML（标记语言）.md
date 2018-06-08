# chapter1:理解HTML

<html>
<head>
    <style>
        body 
        {
        /*width: 45em;*/
        border: 1px solid #ddd;
        outline: 1300px solid #fff;
        margin: 16px auto;
        }
        .left-div 
        {width:17%;
        float:left;
        padding-right: 10px;
        position: fixed;
        overflow-y:scroll;
        height: 80%}
        .right-div 
        {
        width:80%;
        float:right;
        padding-left: 10px;
        }
    </style>
</head>
<body>
    <!--article标签中就是我们编写的文本内容-->
    <article>
        <div class="left-div">这里是[TOC]命令生成的目录</div>
        <div class="right-div">这里是正文部分</div>
    </article>
</body>
</html>

## 清单

### 概念
* [Web服务器](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#web%E6%9C%8D%E5%8A%A1%E5%99%A8)

* [HTML](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#html)

* [CSS](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#css)

* [元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#%E5%85%83%E7%B4%A0)

* [属性](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#%E5%B1%9E%E6%80%A7)



* [`<html>`元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#html%E5%85%83%E7%B4%A0)

* [`<head>`元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#head%E5%85%83%E7%B4%A0)

* [`<body>`元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#body%E5%85%83%E7%B4%A0)

* [`<style>`元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3ML%EF%BC%88%E6%A0%87%E8%AE%B0%E8%AF%AD%E8%A8%80%EF%BC%89#style%E5%85%83%E7%B4%A0)


### 任务：制作Starbuzz网站

- [制作文本版本](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E5%88%B6%E4%BD%9C%E6%96%87%E6%9C%AC%E7%89%88%E6%9C%AC)
- [加上HTML标记](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E5%8A%A0%E4%B8%8Ahtml%E6%A0%87%E8%AE%B0)
- [制作一个mission页面](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E5%88%B6%E4%BD%9C%E4%B8%80%E4%B8%AAmission%E9%A1%B5%E9%9D%A2)
- [增加`<style>`元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E5%A2%9E%E5%8A%A0style%E5%85%83%E7%B4%A0)
- [添加CSS](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E6%B7%BB%E5%8A%A0css)
- [更新mission页面](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter1:%E7%90%86%E8%A7%A3HTML#%E6%9B%B4%E6%96%B0mission%E9%A1%B5%E9%9D%A2)

## 概念

### Web服务器
> 存储并提供由HTML和CSS创建的网页，浏览器获取页面，并根据HTML和CSS显示网页内容。

### HTML
> 超文本标记语言（HyperText Markup Language）的缩写，用来建立网页的结构。

### CSS
>  层叠样式表（Cascading Style Sheets）的缩写，用来控制HTML的表现。

### 元素
> 通过HTML，我们利用标记来表示内容提供结构。我们把匹配标记以及标记包围的内容，成为元素。
       元素=开始标记+内容+结束标记
```
<p> Chiina </p>
```

### 属性
> 属性提供一个元素的附件信息。比如`<style>`元素的`type`可以指定是什么类型的样式（比如`text/CSS`）
可以写成
```
<style type="text/css">
```
####  属性的写法

```
属性名="属性值"
```


#### 属性写法举例
![image](https://user-images.githubusercontent.com/19257507/41145157-c61724a4-6b31-11e8-815d-ba72e98ddf2f.png)

![image](https://user-images.githubusercontent.com/19257507/41146551-4d3ffe48-6b36-11e8-8e25-dc85ae925f2c.png)

#### 如何知道元素有哪些属性

> 一个给定元素只能使用某些特定的属性。

参考书《HTML & XHTML: The Definitive Guide》(O' Relly)


### `<html>`元素
> 所有页面都要有一个`<html>`元素，内含一个`<head>`元素和`<body>`元素。


### `<head>`元素
> 放置网页的信息，比如`<title>`,`<style>`，`<meta>`,`<link>`等元素。

### `<body>`元素
> 放的是你在浏览器里看到的东西。

###  '<style>'元素
> 用于放入CSS规则


* 来源：《Head First HTML 与 CSS》(中文第二版)P36，51,52

## 任务：制作Starbuzz网站

### 制作文本版本
1. 将文字输入到notepad中，【编码】选择【以utf-8格式编码】，保存为`index.html`。
```
Starbuzz Coffee Beverages

House Blend, $1.49
A smooth, mild blend of coffees from Mexico, Bolivia and Guatemela.



Mocha Cafe Latte, $2.35
Espresso, steamed milk and chocolate syrup.

Cappuccino, $1.89
A mixture of expresso, steamed milk and foam.


Chai Tea, $1.85
A spicy drink made with black tea, spices, milk and honey.
```

2.双击打开index.html，在浏览器中显示如下

![image](https://user-images.githubusercontent.com/19257507/39911655-be768050-552e-11e8-903d-4d9a81f795af.png)


###  加上HTML标记
添加`<h>``<p>`元素

添加`<html>`、`<head>`、`<title>`、`<body>`元素
```
<html>
	<head>
		<title>Starbuzz Coffee</title>	
	</head>
	

<body>
	<h1>Starbuzz Coffee Beverages</h1>

	<h2>House Blend, $1.49</h2>
	<p>A smooth, mild blend of coffees from Mexico, Bolivia and Guatemela.
</p>


	<h2>Mocha Cafe Latte, $2.35</h2>
	<p>Espresso, steamed milk and chocolate syrup.</p>

	<h2>Cappuccino, $1.89</h2>
	<p>A mixture of expresso, steamed milk and foam.</p>


	<h2>Chai Tea, $1.85</h2>
	<p>A spicy drink made with black tea, spices, milk and honey.</p>
</body>

</html>

```



效果如下

![image](https://user-images.githubusercontent.com/19257507/39912139-4f185722-5530-11e8-9c07-34837237713d.png)



资料来源：
《Head+First+HTML与CSS（第2版）》，P23
![image](https://user-images.githubusercontent.com/19257507/39912020-d70e7414-552f-11e8-8b1c-16c9415739ab.png)

###  制作一个mission页面

制作一个mission页面，保存为`mission.html`

```
<html>
	<head>
		<title>Starbuzz Coffee's Mission</title>
	</head>
	

<body>
<h1>Starbuzz Coffee's Mission</h1>

<p>To provide all the caffeine that you need to power your life.</p>

<p>Just drink it.</p>

</body>
</html>

```
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/39916329-b749e688-553c-11e8-8334-4c4e16a454d5.png)


###  增加`<style>`元素


资料来源
《Head+First+HTML与CSS（第2版）》，P29
![image](https://user-images.githubusercontent.com/19257507/39916395-e7e80946-553c-11e8-823a-151a90a85661.png)

###  添加CSS
在style里加上body的属性。
```
<html>
	<head>
		<title>Starbuzz Coffee</title>
		<style type="text/css">
		    body{
				background-color: #d2b48c;
				margin-left: 20%;
				margin-right: 20%;
				border: 2px dotted black;
				padding: 10px 10px 10px 10px;
				font-family: sans=serif;
			}
		</style>
	</head>
	

<body>
	<h1>Starbuzz Coffee Beverages</h1>

	<h2>House Blend, $1.49</h2>
	<p>A smooth, mild blend of coffees from Mexico, Bolivia and Guatemela.
</p>


	<h2>Mocha Cafe Latte, $2.35</h2>
	<p>Espresso, steamed milk and chocolate syrup.</p>

	<h2>Cappuccino, $1.89</h2>
	<p>A mixture of expresso, steamed milk and foam.</p>


	<h2>Chai Tea, $1.85</h2>
	<p>A spicy drink made with black tea, spices, milk and honey.</p>
</body>

</html>
````
结果如下
![image](https://user-images.githubusercontent.com/19257507/39918940-ab9373f6-5544-11e8-9681-6e6570e6c706.png)


资料来源：
《Head+First+HTML与CSS（第2版）》，P31
![image](https://user-images.githubusercontent.com/19257507/39918911-8ff3ee78-5544-11e8-80d2-bfdbb6bcd448.png)


###  更新mission页面
在`mission.html`里添加css的body属性。
```
<html>
	<head>
		<title>Starbuzz Coffee's Mission</title>
		<style type="text/css">
		    body{
				background-color: #d2b48c;
				margin-left: 20%;
				margin-right: 20%;
				border: 2px dotted black;
				padding: 10px 10px 10px 10px;
				font-family: sans=serif;
			}
		</style>
	</head>
	

<body>
<h1>Starbuzz Coffee's Mission</h1>

<p>To provide all the caffeine that you need to power your life.</p>

<p>Just drink it.</p>

</body>
</html>

```
效果如下
![image](https://user-images.githubusercontent.com/19257507/39919311-bcfd0a2a-5545-11e8-8872-1ea917331dcb.png)



## CHANGELOG
20180608 修改题目，增加"概念"


