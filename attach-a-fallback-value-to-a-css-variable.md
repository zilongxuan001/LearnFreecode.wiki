## 理解

当你使用你的变量作为CSS的属性值，你可以使用备用值，以防你浏览器不识别你的变量。

注意：备用值不是用来增加浏览器的通用性，在IE浏览器上也不能用。备用值用于浏览器不识别你的变量时的一个替代。

举例
```
background: var(--penguin-skin, black);
```

这样的话，如果你`--penguin-skin`不管用的话，就使用`black`。

## 来源

[Basic CSS: Attach a Fallback value to a CSS Variable | Learn freeCodeCamp](https://learn.freecodecamp.org/responsive-web-design/basic-css/attach-a-fallback-value-to-a-css-variable)

## CHANGELOG

2018-10-9 11:08:14