# CSS变量的继承

## 理解
当你创造了一个变量，你就可在元素内部使用它。当然，你可以在任何继承该元素的元素内使用它，这就是继承。

由于有继承，CSS变量经常被定义在`:root`元素内。

你可以把`:root`元素作为HTML文档的容器，就像`html`元素作为`body`元素的容器。

在`:root`内创造你的变量，这样整个页面的元素都能使用。

```
<style>
  :root {
    
    /* add code below */
    --penguin-belly: pink;
    /* add code above */
  }
<style>  
```

## 来源
[Basic CSS: Cascading CSS variables | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/basic-css/cascading-css-variables)

## CHANGELOG
2018-10-18 14:03:42