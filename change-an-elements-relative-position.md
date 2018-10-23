# 改变元素的相对位置

## 理解
CSS将每个HTML元素视为一个盒子，这就是通常说的`CSS Box Model`。

块水平的条目自动开始新的一行，想想标题，段落和组块。而行内条目（比如图片和span）包含着内容。

默认的元素布局是被称为文档自然流（normal flow），但是CSS提供了位置属性来覆盖它。

当元素的位置被设置为`relative`,它允许你详细指出CSS在页面的自然流中是如何相对它现在的位置移动它的。

它和CSS的偏移属性（left,right,top 和bottom）是成套使用的，后者是用来说明移动了多少px,百分比或者em。

下面举例说明移动段落偏离10px
```
p {
   position: relative;
   bottom: 10px;
}
```
改变元素的位置（position）并不会移动




## 来源



## CHANGELOG
