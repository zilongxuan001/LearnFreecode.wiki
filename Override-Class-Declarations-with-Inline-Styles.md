行内样式（inline-styles）可以覆盖所有的CSS样式（id，class, body）

举例如下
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
    color: pink;
  }
  .blue-text {
    color: blue;
  }
</style>
<h1 style="color:white" id="orange-text" class="pink-text blue-text">Hello World!</h1>
```
由于`style="color:white"`高于CSS样式，所以h1颜色为白色。

浏览器中显示如下
![image](https://user-images.githubusercontent.com/19257507/36658571-23d3ec9c-1b0c-11e8-9a8c-a57349897550.png)


