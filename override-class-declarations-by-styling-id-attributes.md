## 理解

id> class下边 > class上边 > body

id样式可以覆盖class样式，无论id在class上面还是下面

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
  
  #orange-text{
    color:orange;
  } 
  
  .blue-text {
    color: blue;
  }
</style>
<h1 class="pink-text blue-text" id="orange-text">Hello World!</h1>

```
在CSS中，class`blue-text`虽然在id`orange-text`下面，但是id的优先级高于class，所以h1的颜色为桔色。

在浏览器中显示如下
![image](https://user-images.githubusercontent.com/19257507/36658231-98663580-1b0a-11e8-8cf2-fe464de82e10.png)


## 来源
[Basic CSS: Override Class Declarations by Styling ID Attributes | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/basic-css/override-class-declarations-by-styling-id-attributes)

## CHANGELOG

2018-10-7 16:41:12