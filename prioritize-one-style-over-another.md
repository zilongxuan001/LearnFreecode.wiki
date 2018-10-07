## 理解
在CSS中，class的优先级，会高于body的优先级。

样式如下：
```
<style>
  body {
    background-color: black;
    font-family: Monospace;
    color: green;
  }
  
  .pink-text{
    color: pink;
  }
</style>
<h1 class="pink-text">Hello World!</h1>

```
class`pink-text`设置字体为粉色，body设置字体颜色为绿色，由于class的优先级比较高，h1的颜色为粉色。
浏览器显示如下
![image](https://user-images.githubusercontent.com/19257507/36657411-7b045434-1b07-11e8-9ba3-09c59ef9fdd4.png)

## 来源
[Basic CSS: Prioritize One Style Over Another | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/basic-css/prioritize-one-style-over-another)

## CHANGELOG