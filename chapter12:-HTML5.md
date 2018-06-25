## 知识清单

* [HTML5新标记](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#html5%E6%96%B0%E6%A0%87%E8%AE%B0)
* [新标记的意义](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#%E6%96%B0%E6%A0%87%E8%AE%B0%E7%9A%84%E6%84%8F%E4%B9%89)
* [如何查找浏览器是否支持HTML5新元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#%E5%A6%82%E4%BD%95%E6%9F%A5%E6%89%BE%E6%B5%8F%E8%A7%88%E5%99%A8%E6%98%AF%E5%90%A6%E6%94%AF%E6%8C%81html5%E6%96%B0%E5%85%83%E7%B4%A0)
* [如何建网页](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#%E5%A6%82%E4%BD%95%E5%BB%BA%E7%BD%91%E9%A1%B5)
* [div、 article和section的区别](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#div-article%E5%92%8Csection%E7%9A%84%E5%8C%BA%E5%88%AB)
* [time元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#time%E5%85%83%E7%B4%A0)
* [`<header>`和`<footer>`](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#header%E5%92%8Cfooter)`
* [导航](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#%E5%AF%BC%E8%88%AA)
* [Web视频](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter12:-HTML5#web%E8%A7%86%E9%A2%91)



***
***

## HTML5新标记
都有哪些HTML5新标记？都有哪些功能？

这些新标记的意义在于哪里？



## HTML5新标记
 ***
### `<section>` 
 表示区段，几个相关的内容。
> 一个主体性内容分组，通常包含一个首部（header），或尾部（footer）。

> 用于对相关的内容分组。

 ***
### `<article>`  
 表示独立的文章。

> 页面中一个独立的组成部分。
> 类似博客帖子、论坛帖子和新闻报道等独立的内容`。

 ***
### `<aside>`  
 放侧边栏。

> 用于表示不作为页面主要内容的次要内容，如插图和边栏`。


 ***
### `<nav>`
 做导航栏。

> 所包含的内容用于组织网站导航链接。


 ***
### `<header>`

 头部，不仅可以放到页眉，也可以在`<article>`的里面。

> 放在页面顶部的内容，或者放在页面某个区块的顶部。

> 将标题、logo和署名等通常放到页面或区块最上方的内容组织在一起。


 ***
### `<footer>`
 
尾部，不仅可以放到页尾，也可以放在`<article>`里面

>  放在页面底部的内容，或者放在页面某个区块的底部。
> 将诸如文档信息、法律措辞和版权说明等通常放在页面或区块最下方的内容组织在一起。



 ***
### `<time>`     

 > 用来标记时间和日期

> 可以包含日期或时间，也可以同时包含日期和时间。






*** 
### `<mark>`

> `<mark>`用于显示某些文本，就像马克笔一样

用法
```
<p><mark>肉菜追溯</mark>为菜篮子保驾护航</p>
```
显示
![image](https://user-images.githubusercontent.com/19257507/41709524-f47627e8-7575-11e8-89af-ddf76b4f6d3a.png)

 ***
###  `<video>`

用于为页面增加视频。

*** 
### `<audio>`

> 增加音频。

*** 
### `<progress>`

> 显示任务的完成进度
用法
```
<progress value="22" max="100">
</progress>
```
显示

![image](https://user-images.githubusercontent.com/19257507/41709344-871769be-7575-11e8-80bd-e765aea5eaf2.png)


*** 
### `<meter>`

> 显示某个范围的度量，比如显示温度

用法
```
<meter value="40" min="0" max="100">30/100</meter><br>
<meter value="0.6">60%</meter>
```
显示
![image](https://user-images.githubusercontent.com/19257507/41709630-3de3596e-7576-11e8-84d7-d385ff96447c.png)


*** 
### `<canvas>`

> 显示利用JavaScript绘制的图像和动画


*** 
### `<figure>`

> 定义类似照片、图表甚至代码清单等独立的内容。

***
***
### 新标记的意义

新标记可增加语义意义，让编程人员和程序更容易识别代码的意义。

> 帮助建立页面结构

>  提供更多含义。对于浏览器、搜索引擎和构建Web页面的应用来说，利用这些含义，就能确定如何处理页面的不同部分。Web开发人员也更容易理解。


来源：《Head First HTML 与 CSS》(中文第二版)P547，572，595







***
***
## 如何查找浏览器是否支持HTML5新元素

> IE8及更早版本、Safari 3及更早版本等较老的浏览器不支持这些新元素。

> 智能手机的移动浏览器支持HTML5新元素。

···
https://caniuse.com/#search=new%20elements
···

来源：《Head First HTML 与 CSS》(中文第二版)P553




***
***
## 如何建网页
（1）画显示页面草图。画出浏览器要显示什么样的页面。
（2）画HTML文档草图。画出框架图，标出需要哪些元素。
（3）编写HTML代码
（4）编写CSS代码


来源：《Head First HTML 与 CSS》(中文第二版)P559-563




***
***
##  div、 article和section的区别

通用程度比较 `<div>` > `<section>` > `<article>`

### `<div>` 

> 仍用于建立结构，将不相关的内容组织在一起。

> eg，只是要增加一个元素以便为页面指定样式，使用`<div>`

> 通常将元素组织在一起来制定样式，或者有些内容不是适合放在HTML5中哪些与结构相关的新元素中，就可以使用`<div>`创建结构。

***

### `<section>`

  将几个相关的内容组合一起。

> eg 增加一个元素来标记一些内容，指示这是由相关内容构成的一个结构明确的区块，使用`<section>`

***
### `<article>` 

> 包含独立的内容，如一个新闻报道、一个博客帖子或一个简短的报告。

用于博客等网页，表示文章、讨论区等内容。

> eg，有些内容可以独立于页面上的其他内容进行重用和分发，使用`<article>`

来源：《Head First HTML 与 CSS》(中文第二版)P564，562



***
***
## time元素
time元素的属性？值的几种表示方法？

### time元素的形式
```
<time date="2018/06/14'>06-14-2018</time>
```

date 表示日期

### 值的集中表示方法


![image](https://user-images.githubusercontent.com/19257507/41704118-fdd54656-7567-11e8-9293-1568ab3e95b2.png)

来源：《Head First HTML 与 CSS》(中文第二版)P565



***
***
## `<header>`和`<footer>`
除了 主页眉，`<header>` 、`<footer>`还可以放在哪里？

每个`<section>`和`<article>`下都有一个`<header>`、`<footer>`吗？


`<header>`和`<footer>`可以放在`<section>`和`<article>`甚至`<aside>`里面。

每个`<section>`和`<article>`下可以都有一个`<header>`。

即使只有一个标题，也可以使用`<header>`。


来源：《Head First HTML 与 CSS》(中文第二版)P567，P562



***
***

## 导航
如何用无序列表做导航栏？

如何删除列表中的项目符号？

如何让列表项`<li>`元素的内容放到一行?

### 无序列表做导航栏

```
<nav>
     <ul>
           <li></li>
           <li></li>
           <li></li>
           <li></li>
     </ul>
</nav>
```
***
### 删除列表中项目符号

在CSS中，设置
```
list-style-type: none;
```


###  `<li>`元素内容设置到一行内

在CSS中设置

```
display: inline;
```

![image](https://user-images.githubusercontent.com/19257507/41705038-710f1cda-756a-11e8-970f-572b7daa0f2a.png)



![image](https://user-images.githubusercontent.com/19257507/41704899-0e12944a-756a-11e8-8d0f-f87c87c3d3b7.png)

来源：《Head First HTML 与 CSS》(中文第二版)P573-575，574




***
***

## Web视频

`<video>`的样式

autoplay属性是做什么用的？

control属性是做什么用的？

什么是布尔属性？

poster属性是做什么用的？

loop属性是做什么用的？

Web视频的src属性做什么用？

preload属性做什么用？

Web视频的width和height属性做什么用？

为什么有的浏览器看不到Web视频？

Web视频格式有哪几种？（P586）如何处理?（P589）

如何处理Web视频不同的格式？

如何插入Flash?

***
### `video`的样式
```
<video controls autoplay width="512" height="288" src="video/tweetsip.mp4"></video>
```



***
### autoplay属性
> autoplay属于布尔属性，可以有，也可以没有。

> autoplay属性告诉浏览器，一旦有了足够的数据就开始播放视频。

autoplay属性可以让视频自动播放。如果无`autoplay`属性，则只能点击后才能播放视频。



***
### control属性
> control属于布尔属性，可以有，也可以没有。

> `control`属性提供视频内置的控件，控制播放、暂停和调节音量等。如果无`control`属性，浏览器没有这些控件。

> 不同浏览器，`<control>`提供的控件不同。

> 在《Head First HTML5 Programming》中就实现了自己定制控件。


***
### 布尔属性
布尔属性，就是没有值的属性，如果属性存在，则有这个属性，如果属性不存在，则无这个属性。

autoplay属性和control属性都是布尔属性。



***
### poster属性

`poster`属性就是为视频增加个海报。因为如果视频不播放时，是黑屏状态。增加海报（就是张图片）可以显得比较好看。

> 浏览器会把视频的第一帧设为“海报”图像，而视频的第一帧往往为黑屏图像。如果没有autoplay，则可以看见这个图像。
```
poster-"images/apple.png"
```


***
### loop属性
> loop属性也是布尔属性，有loop属性，视频在播放结束之后就会自动重新开始播放视频。



***
### Web视频的src属性

`src`属性放置视频的地址。

```
src="video/apple.mp4"
```


***
### preload属性

preload属性，控制是否提前下载内容。

> preload属性用来细粒度地控制视频如何加载，以实现优化。

> 通常，浏览器会根据是否设置autoplay以及用户带宽来选择加载多少视频。

> `preload: none;`   覆盖浏览器的设置，在用户真正“播放”视频之前不加载视频

> `preload: metadata;`  下载视频元数据，但不下载视频内容

> `preload: auto;`     让浏览器做决定



***
### Web视频的width和height属性

Web视频的width和height属性，控制视频显示区的长度和宽度

一般视频长宽比是4:3，或者16:9，如果设置的长度和宽度的比值不是4:3，或者16:9，则相应的会在视频左右两边（pillar-boxed）或上下（letter-boxed）出现黑边。

![image](https://user-images.githubusercontent.com/19257507/41706895-7a7e0e20-756f-11e8-9063-30b54cf898ca.png)


***
### 有的浏览器看不到Web视频

这是因为浏览器支持不通的视频格式。



***
### Web视频格式

> HTML5规范允许采用任何视频格式，具体支持哪些格式由浏览器实现来决定。

主流浏览器主要使用3种不同视频格式，每种格式包括一个容器类型，以及一个视频编码和音频编码

#### MP4容器： 

包含H.264视频编码   AAC音频编码

支持的浏览器：Safari和IE9+，以及一些Chrome的版本

文件扩展名： .mp4

#### Ogg容器

包含 Theora视频编码   Vorbis音频编码

支持的浏览器：Firefox、 Chrome和Opera

文件扩展名 .ogv

#### WebM容器

包含 Vp8视频编码    Vorbis音频编码

支持的浏览器： Firefox、 Chrome和Opera

文件扩展名是.webm 


**备注**

>  容器 ：container，用来包装视频、音频和元数据信息的文件格式。通常的容器格式有 MP4、WebM、  Ogg 和Flash Video。

> 编解码器：codec，用来对一种特定视频或音频编码完成编码和解码的软件。流行的Web编解码器有 H.264、VP8、Theora、ACC和Vorbis。



***
### Web视频格式处理
使用`<source>`元素处理不同的视频格式

![image](https://user-images.githubusercontent.com/19257507/41707948-e1b25e5a-7571-11e8-8f20-3264e23f2672.png)

更具体的指定视频格式

![image](https://user-images.githubusercontent.com/19257507/41708327-e65e2eba-7572-11e8-9c28-99e5c671baf3.png)

想了解更多视频格式的type类型，可以登录`https://wiki.whatwg.org/wiki/Video_type_parameters`查看。


***
### 如何插入Flash

尽量使用`<video>`，因为在移动端比如手机上，没法看Flash，用video更方便。

也可以把Flash作为备用选择，使用`<object>`元素插入Flash。

![image](https://user-images.githubusercontent.com/19257507/41708892-68b285ae-7574-11e8-8fd0-0baa41bb8046.png)







来源：《Head First HTML 与 CSS》(中文第二版)P581，582，583，584，585，586

Web视频格式相关网站
https://en.wikipedia.org/wiki/HTML5_viedo

https://caniuse.com/#search=video


