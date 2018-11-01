# 使用CSS和HTML创造一个更复杂的形状



## 理解

这次只用CSS创造一个心形。

首先，你需要理解伪元素`::before`和`::after`。这些伪元素被用于被选择元素的前边或后边添加事物。

接下来的例子，`::before`伪元素被用于通过class`heart`调整元素的角度。

```
.heart::before {
   content: "";
   background-color: yellow;
   border-radius: 25%;
   position: absolute;
   height: 50px;
   width: 70px;
   top: -70px;
   left: 5px;
}

```
`::before`和`::after`伪元素必须要有`content`属性。这个属性通常用于添加图片或文字到被选择的元素。

当`::before`和`::after`伪元素被用于改变形状，`content`属性仍然必须有，但是可以设置为空字符串。

在上面的例子，class`heart`的元素有了一个`::before`伪元素，可以产生一个黄色的角度，`height`为50px，`width`为70px。

这个角度的圆角使用`border-radius`,值为25%；位置为绝对的，离左边50px，离上边50px。



## 练习

把这个屏幕上的元素变成心形。在`heart::after`选择器里，改变`background-color`为粉色，`border-radius`为50%。

然后，使用class`heart`定位元素，填充`tansform`属性。使用`rotate()`功能调整为-45度。（`rotate()`作用和`skewX()`、`skewY()`一样。）

最后，在`heart::before`选择器，设置`content`属性为空字符串。

```
<style>
.heart {
  position: absolute;
  margin: auto;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  background-color: pink;
  height: 50px;
  width: 50px;
  transform: rotate(-45deg);
}
.heart::after {
  background-color: pink;
  content: "";
  border-radius: 50%;
  position: absolute;
  width: 50px;
  height: 50px;
  top: 0px;
  left: 25px;
}
.heart::before {
  content:"" ;
  background-color: pink;
  border-radius: 50%;
  position: absolute;
  width: 50px;
  height: 50px;
  top: -25px;
  left: 0px;
}
</style>
<div class = "heart"></div>
```


## 来源
[Applied Visual Design: Create a More Complex Shape Using CSS and HTML | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/applied-visual-design/create-a-more-complex-shape-using-css-and-html)


## CHANGELOG

2018-11-1 09:08:56