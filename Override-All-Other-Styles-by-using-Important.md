为什么要覆盖CSS样式？

这是因为很多情况下，你会使用CSS库。CSS库会覆盖你的CSS样式。当你确定一个元素需要一个特殊的样
时，就需要覆盖CSS库的样式。

在你的CSS中加入`!important`，就能够覆盖所有样式。

```
<style>
  body {
    background-color: black;
    font-family: Monospace;
    color: green;
  }
  #orange-text {
    color: orange;
  }
  .pink-text {
    color: pink !important;
  }
  .blue-text {
    color: blue;
  }
</style>
<h1 id="orange-text" class="pink-text blue-text" style="color: white">Hello World!</h1>

```

在class`.pink-text`中加入了` color: pink !important;`，那么h1颜色就会变成粉色。

在浏览器中显示如下
![image](https://user-images.githubusercontent.com/19257507/36658918-980b35a6-1b0d-11e8-8f8d-0948944fcf40.png)

