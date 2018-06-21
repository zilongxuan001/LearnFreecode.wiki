# chapter2: 深入了解HTML的HT

## 知识清单

[概念](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#%E6%A6%82%E5%BF%B5)

* [`<a>`](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#a)

* [href](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#href)

* [相对路径](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#%E7%9B%B8%E5%AF%B9%E8%B7%AF%E5%BE%84)


[任务：制作lounge页面](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#%E4%BB%BB%E5%8A%A1%E5%88%B6%E4%BD%9Clounge%E9%A1%B5%E9%9D%A2)

[正确的建立网站步骤](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#%E6%AD%A3%E7%A1%AE%E7%9A%84%E5%BB%BA%E7%AB%8B%E7%BD%91%E7%AB%99%E6%AD%A5%E9%AA%A4)

* [1.规划文档结构](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#1%E8%A7%84%E5%88%92%E6%96%87%E6%A1%A3%E7%BB%93%E6%9E%84)

* [2.设计页面内容](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter2:-%E7%90%86%E8%A7%A3HT#2%E8%AE%BE%E8%AE%A1%E9%A1%B5%E9%9D%A2%E5%86%85%E5%AE%B9)



## 概念

### `<a>`
> `<a>`元素可以创建一个超文本链接，链接到另一个Web页面。

> `<a>`元素的内容会成为Web页面中可单击的文本。

[`<a>`的属性](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter4:-%E6%8A%8A%E7%BD%91%E7%AB%99%E5%8F%91%E5%B8%83%E5%88%B0%E7%BD%91%E4%B8%8A#a%E7%9A%84%E4%B8%89%E4%B8%AA%E5%B1%9E%E6%80%A7)

[`<a>`的装饰](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter8:-%E5%AD%97%E4%BD%93%E5%92%8C%E9%A2%9C%E8%89%B2%E6%A0%B7%E5%BC%8F#%E6%96%87%E6%9C%AC%E8%A3%85%E9%A5%B0)

* 来源：《Head First HTML 与 CSS》(中文第二版)P49 

***
### `href`

> `href`属性告诉浏览器链接的目标文件。

> href的含义是“超文本引用”（hypertextreference）,是互联网或计算机一个资源的别称，通常这个资源就是Web页面。href也可以指向pdf等各种各样的资源。

> 为网站选择的文件名和文件夹名中不要使用空格。

* 来源：《Head First HTML 与 CSS》(中文第二版)P53，69

***
### 相对路径

相对路径是在本地文件夹里建立的路径。

#### 向下链接子文件
形式如下
```
<a href="子文件夹名/子文件名.文件后缀">
```
举例,在fruit文件夹下有一个apple文件夹，里面有张apple的gif图片
```
<a href="apple/apple.gif">apple </a>
```

#### 向上链接父文件

形式如下
```
<a href="../子文件夹名/子文件名.文件后缀">
```
`..`表示父文件夹，`../`就是往上移动一层父文件夹。

举例，在往上两层的父文件夹下，有一个的apple的文件，里面有一个apple的gif图片
```
<a href="../../apple/apple.gif">apple </a>
```

***
##  任务：制作lounge页面

- 创建链接

- 链接属性

- 建立文件夹

- 链接的路径

创建三个页面：lounge.html，directions.html，elixir.html。

其中lounge.html为主页，放在lunge文件夹下，directions.html放在about文件夹下，elixir.html放在beverages文件夹下，图片放入images文件夹下。

文档结构如下

![image](https://user-images.githubusercontent.com/19257507/40091332-95b772e6-58e9-11e8-971c-e4481f79b63f.png)

![image](https://user-images.githubusercontent.com/19257507/40091346-a8b1cad6-58e9-11e8-8e69-188de9b720ca.png)
![image](https://user-images.githubusercontent.com/19257507/40091354-aed946aa-58e9-11e8-9aac-f54b425da6b4.png)
![image](https://user-images.githubusercontent.com/19257507/40091359-b537901a-58e9-11e8-93fb-36da6bed39e9.png)


## 正确的建立网站步骤
### 1.规划文档结构

- 页面的名称和功能
- 文件夹的名称和功能
- 哪些页面放入什么文件夹中
- 页面如何连接

### 2.设计页面内容

#### lounge.html
代码
```
<html>
  <head>
    <title>Head First Lounge</title>
  </head>
  <body>
    <h1>Welcome to the New and Improved Head First Lounge</h1>
    <img src="images/drinks.gif">
    <p>
       Join us any evening for 
       refreshing  <a href="beverages/elixir.html">elixirs</a>, 
       conversation and maybe a game or two of 
       <em>Dance Dance Revolution</em>.
       Wireless access is always provided;  
       BYOWS (Bring your own web server).
    </p>
    <h2>Directions</h2>
    <p>
      You'll find us right in the center of downtown Webville.   
      If you need help finding us, check out 
      our <a href="about/directions.html">detailed directions</a>. 
      Come join us!
    </p>
  </body>
</html>
```
浏览显示
![image](https://user-images.githubusercontent.com/19257507/40091487-a0f3e210-58ea-11e8-8a6a-9d7b51cb0936.png)

####  directions.html
代码
```
<html>
  <head>
    <title>Head First Lounge Directions</title>
  </head>
  <body>
    <h1>Directions</h1>
    <p>Take the 305 S exit to Webville - go 0.4 mi</p>
    <p>Continue on 305 - go 12 mi</p>
    <p>Turn right at Structure Ave N - go 0.6 mi</p>
    <p>Turn right and head toward Structure Ave N - go 0.0 mi</p>
    <p>Turn right at Structure Ave N - go 0.7 mi</p>
    <p>Continue on Structure Ave S - go 0.2 mi</p>
    <p>Turn right at SW Presentation Way - go 0.0 mi</p>
  </body>
</html>
```
浏览器显示
![image](https://user-images.githubusercontent.com/19257507/40091511-cb0a6970-58ea-11e8-8016-14891e36900a.png)

#### elixir.html
代码
```
<html>
  <head>
    <title>Head First Lounge Elixirs</title>
  </head>
  <body>
    <h1>Our Elixirs</h1>

    <h2>Green Tea Cooler</h2>
    <p>
      <img src="../images/green.jpg">
      Chock full of vitamins and minerals, this elixir
      combines the healthful benefits of green tea with
      a twist of chamomile blossoms and ginger root.
    </p>
    <h2>Raspberry Ice Concentration</h2>
    <p>
      <img src="../images/lightblue.jpg">
      Combining raspberry juice with lemon grass,
      citrus peel and rosehips, this icy drink
      will make your mind feel clear and crisp.
    </p>
    <h2>Blueberry Bliss Elixir</h2>
    <p>
      <img src="../images/blue.jpg">
      Blueberries and cherry essence mixed into a base
      of elderflower herb tea will put you in a relaxed
      state of bliss in no time.
    </p>
    <h2>Cranberry Antioxidant Blast</h2>
    <p>
      <img src="../images/red.jpg">
      Wake up to the flavors of cranberry and hibiscus
      in this vitamin C rich elixir.
    </p>
	<p>
		<a href="../lounge.html">Back to the Lounge</a>
	</p>
  </body>
</html>
```
浏览显示

![image](https://user-images.githubusercontent.com/19257507/40091503-b630c954-58ea-11e8-9f2a-268200c30c44.png)

