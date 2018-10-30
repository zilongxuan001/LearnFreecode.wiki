# 使用CSS的`transform`属性在X轴上扭曲元素


## 理解

下一个`transform`属性的功能是`skewX()`，可以在水平角度上扭曲一个元素。

下面的例子是如何在水平的-32度上扭曲`<p>`元素

```
p {
  transform: skewX(-32deg);
}
```



## 练习

使用`transform`属性，在水平角度上扭曲id为`bottom`的元素为24度。

```
<style>
  div { 
    width: 70%;
    height: 100px;
    margin:  50px auto;
  }
  #top {
    background-color: red;
  }
  #bottom {
    background-color: blue;
    transform: skewX(24deg);
  }
</style>

<div id="top"></div>
<div id="bottom"></div>
```


## 来源

[Applied Visual Design: Use the CSS Transform Property skewX to Skew an Element Along the X-Axis | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/applied-visual-design/use-the-css-transform-property-skewx-to-skew-an-element-along-the-x-axis)

## CHANGELOG
2018-10-30 15:20:39