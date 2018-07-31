## 知识清单

-  [概念](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E6%A6%82%E5%BF%B5)
     - [`<q>`](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#q)
  
     - [`<blockquote>`](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#blockquote)
  
     - [`<em>`](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#em)



- [Web页面建设](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#web%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE)


- [如何从无到有的建立网页](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E5%A6%82%E4%BD%95%E4%BB%8E%E6%97%A0%E5%88%B0%E6%9C%89%E7%9A%84%E5%BB%BA%E7%AB%8B%E7%BD%91%)
  - [草图](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E8%8D%89%E5%9B%BE)
  - [略图](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E7%95%A5%E5%9B%BE)
  - [网页](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E7%BD%91%E9%A1%B5)


- [内联元素和块元素](https://github.com/zilongxuan001/LearnFreecode/wiki/chapter3%EF%BC%9AWeb%E9%A1%B5%E9%9D%A2%E5%BB%BA%E8%AE%BE#%E5%86%85%E8%81%94%E5%85%83%E7%B4%A0%E5%92%8C%E5%9D%97%E5%85%83%E7%B4%A0)

## 概念

### `<q>`
> 简短引用使用`<q>`，把一个引用放在现有的文字里，作为其中一部分

> 浏览器会在`<q>`引用的内容两边加双引号，但不是所有浏览器都加双引号。


来源：Head First HTML与CSS，P86，92

### `<blockquote>`

> 长引用使用`<blockquote>`，引用一段或多段文字。

> `<blockquote>`元素的内容会自成一段，而且会缩进，如果有多个段落 ，每个段落也自成一段且缩进。

> 有些浏览器会缩进，有些不会。

> 可嵌套`<q>`。

来源：Head First HTML与CSS，P92

### `<em>`

> 如果你引用某人的话，其中确实强调了某个词，或者你想强调引用中的某个重点，则可以在引用中使用`<em>`


来源：Head First HTML与CSS，P92






## Web页面建设

为一本日志建立网站。
学习

- `<q></q>``<blockquote></blockquote>`

- 块元素和内联元素。先写块元素，再写内联元素。

-  void元素，只有开放标签，没有闭合标签的元素

- `<br>`换行

- 有序列表、无序列表、定义列表

- 嵌套

-  字符实体

## 如何从无到有的建立网页

草图→略图→网页

草图：将内容根据结构分组，形成组块

略图：隐去内容，创建空白内容区，贴上元素

网页：标签+内容(文字/图片)，形成网页。（设计页面时，先写块元素，再写内联元素完善）

### 草图
![image](https://user-images.githubusercontent.com/19257507/40042992-b357d4a6-5855-11e8-8139-51460c56b60f.png)


来源：Head First HTML与CSS，P80

### 略图
![image](https://user-images.githubusercontent.com/19257507/40043026-d16d0664-5855-11e8-92b6-f46d20a8da3e.png)

![image](https://user-images.githubusercontent.com/19257507/40043062-ebf886ac-5855-11e8-8d12-f59923e0c1c6.png)

来源：Head First HTML与CSS，P81-82

### 网页

![image](https://user-images.githubusercontent.com/19257507/40043153-31482942-5856-11e8-8ed0-4eba285e4166.png)


来源：
Head First HTML与CSS，P83


## 内联元素和块元素

`<a>`既可以是内联元素，也可以是块元素

`<br>` 属于块元素和内联元素的模糊地段

`<li>` 块元素，里面可以嵌套其他元素。
