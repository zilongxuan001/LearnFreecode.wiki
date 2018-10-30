#使用CSS`transform`属性从Y轴方向扭曲一个元素


## 理解

考虑到`skewX()`的功能可以在水平轴上扭曲元素，那么使用`skewY()`就能在垂直方向上扭曲元素。


## 练习

使用`transform`属性，在Y轴上设置id为`top`的元素偏移角度为`-10deg`。

```
<style>
  div { 
    width: 70%;
    height: 100px;
    margin: 50px auto;
  }
  #top {
    background-color: red;
    transform: skewY(-10deg);
    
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

[Applied Visual Design: Use the CSS Transform Property skewY to Skew an Element Along the Y-Axis | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/applied-visual-design/use-the-css-transform-property-skewy-to-skew-an-element-along-the-y-axis)

## CHANGELOG
2018-10-30 15:32:44