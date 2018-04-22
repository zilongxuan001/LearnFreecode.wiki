# Use Responsive Design with Bootstrap Fluid Containers 

Bootstrap是CSS的响应式框架之一，能够测出你的屏幕宽度并自动调整元素大小，所以是一种响应式设计（Responsive Design）.

有了响应式设计，就不用需要在你的网页上设计移动端的版本，HTML会自动调整任何屏幕宽度下元素布局。

使用方法
添加以下代码到 HTML顶端
```
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.1/css/bootstrap.min.css"/>
```

然后将所有的HTML放到`<div></div>`里，

最后添加`container-fluid`

```
<div class="container-fluid">

</div>
```



# Make Images Mobile Responsive 

在图片里添加class `img-responsive`，让图片自响应。

```
<img class="responsive">
```

# Center Text with Bootstrap 

使用Bootstrap，可以让标题元素居中。

居中的class为`text-center`，样式如下

```
<h2 class="red-text text-center">your text</h2>

```

# Create a Bootstrap Button

Bootstrap有自己的按钮样式，比HTML的样式好看。

class名称为`btn`，样式如下

```
<button class="btn">Like</button>
```
浏览器中显示如下
![image](https://user-images.githubusercontent.com/19257507/36704413-3b220e1c-1b9b-11e8-8d8d-3ae048f14d73.png)


# Create a Block Element Bootstrap Button

按钮元素加上class`btn-block`，按钮的水平边界可以扩充到屏幕边上，样式如下

```
<button class="btn btn-block">文本</button>
```
注意，使用`btn-block`时，`btn`不能少。

浏览器样式如下
![image](https://user-images.githubusercontent.com/19257507/36704658-3ad49c30-1b9c-11e8-8f2c-4e836e9a849f.png)

 

# Taste the Bootstrap Button Color Rainbow 

class `btn-primary`在APP中经常使用，尤其是你的用户经常使用的按钮时，可以添加该class。

添加`btn-primary`后，按钮颜色为蓝色，样式如下，

```
<button class="btn btn-block btn-primary">Like</button>
```

浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36705503-7b57b784-1ba0-11e8-88c6-25dddfdc5c18.png)




# Call out Optional Actions with Button Info 

对于按钮，Bootstrap给了很多预定义的颜色。

class `btn-info` 用于用户可选动作的提示。颜色为浅蓝色。

样式如下

```
<button class="btn btn-block btn-info">Info</button>
```

浏览器显示如下

![image](https://user-images.githubusercontent.com/19257507/36705747-ad7c75a0-1ba1-11e8-8036-01eb29c6c442.png)




# Warn your Users of a Dangerous Action 

class `btn-danger`是一种按钮颜色，主要用于提醒用户按这个按钮的行为是具有破坏性的，比如可以删掉一张图片。

样式如下
```
<button class="btn btn-block btn-danger">Delete</button>
```
浏览器中显示如下
![image](https://user-images.githubusercontent.com/19257507/36706112-452628dc-1ba3-11e8-83e1-93d14475f211.png)




# Use the Bootstrap Grid to Put Elements Side By Side 

Bootstrap是一个自响应的栅格系统，可以很容易地排列元素。

Bootstrap大部分的class可以用到`<div></div>`元素中。

下图是12列的栅格系统


![image](https://user-images.githubusercontent.com/19257507/36706630-affeae84-1ba5-11e8-8b0e-3ec6cfc2146e.png)

在这个图中，用了`col-md-*`class。主要用于笔记本(.aptop)等中等屏幕（medium-sized-screen）

`md`意思是中等，medium。

`*`是要分成的列的数量。


我们使用`col-xs-*`class。主要用于手机登小屏幕（extra-small mobile phone screen）

`xs` 意思是extra small

`*`意思是要分成的列的数量。


样式1
```
<div class="row">
    <div class="col-xs-4">
      <button class="btn btn-block btn-primary">Like</button>
      <button class="btn btn-block btn-info">Info</button>
      <button class="btn btn-block btn-danger">Delete</button>
    </div>
  </div>
```
则浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36706940-21c47296-1ba7-11e8-899b-0210f490a1c7.png)


样式2
```
<div class="row">
    <div class="col-xs-4">
      <button class="btn btn-block btn-primary">Like</button>
    </div>
    <div class="col-xs-4">
      <button class="btn btn-block btn-info">Info</button>
    </div>
    <div class="col-xs-4">
      <button class="btn btn-block btn-danger">Delete</button>
    </div>
  </div>
```
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36706900-ee8c4ad4-1ba6-11e8-9203-659d83d1d083.png)




# Ditch Custom CSS for Bootstrap 

Bootstrap的`text-primary`可以设置字体颜色为蓝色，样式如下

```
<h2 class="text-primary">CatPhotoApp</h2>
```
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36707670-46ee09d0-1baa-11e8-9a69-e0c2020faa36.png)

 
# Use Spans for Inline Elements 

可以用span创造行内元素。

行内元素和块水平元素区别如下图

![image](https://user-images.githubusercontent.com/19257507/36708378-ae0ddebc-1bad-11e8-984d-fd5bc22c7630.png)


使用`<span></span>`，可以把不同元素放在一起，甚至为同一元素的不同部分设置不同的样式。

样式举例如下
```
<p>Things cats <span class="text-danger">love</span>:</p>
```
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36708416-eaf91e18-1bad-11e8-9812-8db9f76bc8a5.png)




# Create a Custom Heading 

设计一个头部导航，就是将标题和图片放在同一行。

使用栅格，样式如下
```
 <div class="row">
    <div class="col-xs-8">
      <h2 class="text-primary text-center">CatPhotoApp</h2>
    </div>
    <div class="col-xs-4">
      <a href="#"><img class="img-responsive thick-green-border" src="https://bit.ly/fcc-relaxing-cat" alt="A cute orange cat lying on its back. "></a>
    </div>
  </div>
```

浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36708806-d864d952-1baf-11e8-9f31-ae04ac1c3fea.png)


# Add Font Awesome Icons to our Buttons 

Font Awesome是个图标库。图标是生动的载体，前缀是`.svg`。

这些图标可以想字体一样对待，用px改变大小。

要想使用Font Awesome，先把下列代码放在HTML顶端

```
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/font-awesome/4.5.0/css/font-awesome.min.css"/>
```
`i`元素最开始是用来把其他元素变成斜体现在最常用来表示图标。

样式1
```
<i class="fa fa-info-circle"></i>
```

样式2

```
<button class="btn btn-block btn-primary"><i class="fa fa-thumbs-up">Like</i></button>
    
```
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36709289-0e402bc4-1bb2-11e8-8c5b-b533000ccb29.png)


# Add Font Awesome Icons to all of our Buttons 

添加两个图标

样式如下

```
<button class="btn btn-block btn-info"><i class="fa fa-info-circle">Info</i></button>

<button class="btn btn-block btn-danger"><i class="fa fa-trash">Delete</i></button>
```

浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36709471-f9b1c338-1bb2-11e8-9a85-700935362149.png)


# Responsively Style Radio Buttons 

# Responsively Style Checkboxes 

# Style Text Inputs as Form Controls 

# Line up Form Elements Responsively with Bootstrap 

# Create a Bootstrap Headline 

# House our page within a Bootstrap Container Fluid Div 

# Create a Bootstrap Row 

# Split your Bootstrap Row 

# Create Bootstrap Wells 

# Add Elements within your Bootstrap Wells 

# Apply the Default Bootstrap Button Style 

# Create a Class to Target with jQuery Selectors 

# Add ID Attributes to Bootstrap Elements 

# Label Bootstrap Wells Incomplete

# Give Each Element a Unique ID Incomplete

# Label Bootstrap Buttons Incomplete

# Use Comments to Clarify Code