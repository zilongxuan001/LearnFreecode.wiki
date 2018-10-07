## 理解

class的样式可以覆盖body的样式

下边的class样式可覆盖上边的class的样式。因为浏览器读取CSS的顺序是从上到下，所以最下面的class优先级最高。


```
<style>
  body {
    background-color: black;
    font-family: Monospace;
    color: green;
  }
  .pink-text {
    color: pink;
  }
  
  .blue-text {
    color: blue;
  }
</style>
<h1 class="pink-text blue-text">Hello World!</h1>

```
由于`blue-text`比`pink-text`位置靠下，所以以blue-text为准。

浏览器中样式如下
![image](https://user-images.githubusercontent.com/19257507/36657652-5b7cca82-1b08-11e8-8cd8-563734d856a0.png)


## 来源
[Basic CSS: Override Styles in Subsequent CSS | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/basic-css/override-styles-in-subsequent-css)

## CHANGELOG
2018-10-7 16:38:53
