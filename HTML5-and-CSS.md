#  Lesson:Say Hello to HTML Elements

`<h1>Hello</h1>`是一个HTML元素

大多数的HTML元素有一个opening tag和一个closing tag.

opening tag 像这样 `<h1>`

closing tag像这样`</h1>`

opening tag和closing tag的区别是closing tag多了一个slash，就是 /。

#  Lesson:Heading with the h2 Elements
元素会告诉浏览器你网站的结构。`h1`元素常用于主标题，`h2`常用于次标题。`h3`、`h4`、`h5`、`h6`元素标明不同的新部分。

#  Lesson:Inform with the Paragraph Element
p元素指网站中的正常大小的段落文本。P是“paragraph”的缩写。
p的写法是
`<p>文本</p>`

# Lesson: Uncomment HTML

注释就是让你的注释留在代码里，却不影响代码本身。

注释也常用于不删除代码，又让代码不起作用。

注释的形式是
```
<!--
代码
-->
```

# Lesson: Comment out HTML
如果你要开始一个注释，开头用`<!--`

如果你要结束一个注释，结尾用`-->`

# Lesson: Fill in the Blank with Placeholder Text
通常使用`lorem ipsum text`作为文字占位符，lorem ipsum，译为“乱数假文”。

# Lesson: Delete HTML Elements
删除不必要的元素，这里删除了h1标题。

# Lesson: Change the Color of Text

使用内联样式(inline style)，修改标题样式

`<h2 style="color: blue">CatPhotoApp</h2>`

其中，
 `<h2></h2>`  是标题元素;

  ` style="  " `     是内联样式;

 ` color: XXXX `    说明设置的是颜色样式;

  ` blue `     说明标题的文字颜色;

  ` CatPhotoApp `    是标题文字，会显示在网页中。


# Lesson: Use CSS Selectors to Style Elements

CSS，即Casading Style Sheets，即层叠样式表，通过在元素`<style></style>`里设置样式。

```
<style>
     h2  {color: red;}
</style>
```

这种属于元素样式，直接设置元素的样式，如颜色，字体，字体大小，图片大小，内外边距等。

`<style></style>`表明是CSS，在里面设置样式

`h2 { }` 表明元素名称，设置的是h2的样式，即所有的h2元素都使用该样式。

`color: ` 表示设置的属性是颜色

` red`  表示字体颜色是红色。



# Lesson: Use a CSS Class to Style an Element


class样式可以在HTML里重复使用。

class样式如下
```
<style>
	.blue-text{
          color: blue;
        }
<style>
```

`<style></style>`表明是样式元素

`.`  表明是class样式

`blue-text` 表明样式名称是 blue-text

`color` 说明属性是颜色

`blue`  说明颜色是蓝色。

HTML引用样式如下：
```
<h2 class="blue-text"></h2>
``` 

`<h2></h2>`说明是元素h2引用该class样式

`class=“ ”` 表明引用的是class样式

`blue- text`  是样式名称

# Lesson: Style Multiple Elements with a CSS Class


可以将CSS的Class样式应用于多个元素

引用样式如下
```
class="your-class-here"
```


# Lesson: Change the Font Size of an Element


设置元素的文字大小

文字大小的CSS形式如下

```
h1 {
   font-size; 30px;
 }
```

`h1` 表示是设置元素h1的样式

`font-size` 表示设置都是字体大小属性

`30px` 说明字体大小为 30px， px 即pixels，像素


# Lesson: Set the Font Family of an Element


为元素设置字体，字体的CSS样式如下

```
h2 {
   font-family: Sans-serif;
 }
```

`h2` 表明设置的是元素h2的样式

`font-family` 表明设置的是字体属性

` Sans-serif ` 表明字体是Sans-serif

字体 有 Sans-serif，Monospace等

# Lesson: Import a Google Font


谷歌的字体为Lobster

想用谷歌字体，必须先引用，在HTML的最上方，插入

```
<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">
```
`href` 表明被链接文档的位置

`rel` 表明当前文档和被链接文档的关系，rel即relationship

`stylesheet` 样式表

`type` ，规定被链接文档的MIME类型

MIME，即多用途互联网邮件扩展类型。


# Lesson: Specify How Fonts Should Degrade



浏览器常用字体 `Monospace`，`Serif`，`Sans-Serif`

一种字体不能用时，浏览器会自动识别下一个字体，CSS形式如下

```
p {
 font-family: Helvetica, Sans-Serif;
}
```



# Lesson: Add Images to your Website



添加图片，使用`<img>` ，样式如下

```
<img src="https://www.your-image-source.com/your-image.jpg" alt="Author standing on a beach with two thumbs up. ">
```
`<img>`  说明是图片元素，‘<img>‘ 是自封闭标签。

‘src="图片地址" ’   表明图片的源位置。

'alt="图片说明"'   说明图片的内容是什么，当图片无法显示时，会显示alt的内容。

# Lesson: Size your Images



设置图片大小，使用`width`，CSS的样式如下

```
<style>
  .larger-image {
    width: 500px;
  }
</style>
```
`.larger-image` 是class的名称，`.`表明是class，`larger-class`是class的名称。

`width:`   表明是图片的宽度属性

`500px`   是图片设置后的大小，px即 pixels.

在HTML中，引用样式如下
```
<img src="#"  alt="" class="larger-image">
```


# Lesson: Add Borders Around your Elements



CSS的图片边框属性有`style`，`color`，`width`， CSS样式如下：

```
<style>
  .thin-red-border {
    border-color: red;
    border-width: 5px;
    border-style: solid;
  }
</style>
```
`.thin-red-border`  表明这是个class，class名称为`thin-red-border`

`border-color` 说明边框颜色属性

`red`  说明边框颜色为红色

`border-width` 说明边框宽度属性

`5px`  说明边框宽度为5 pixels

`border-style`  说明边框样式属性

`solid` 说明边框样式为solid 


在HTML中引用如下

```
<img class="thin-red-border">
```

另外，一个元素可以插入多个class属性，样式如下
```
<img class="class1  class2">
```

# Lesson: Add Rounded Corners with a Border Radius



使用`border-radius`，可以设置边框的圆角大小，CSS样式如下：

```
border-radius: 10px;
```

`border-radius`说明设置的是边框圆角属性

`10px` 说明边框圆角大小为10px


# Lesson: Make Circular Images with a Border Radius


可以用百分比调节边框边角的大小，CSS的样式如下
```
border-radius: 50%;
```

# Lesson: Link to External Pages with Anchor Elements


使用`a`元素（全称“anchor”元素），可以链接到其他页面，在HTML中的形式如下
```
<p>Here's a <a href="http://freecodecamp.org"> link to Free Code Camp</a> for you to follow.</p>
```

`<p></p>`是段落元素

`<a></a>` 是锚定元素

`href="链接地址"` 是链接的外部页面地址

`link to Free Code Camp` 是链接的文字，点击改文字，即可链接到其他页面。


![image](https://user-images.githubusercontent.com/19257507/36580504-82355598-18a3-11e8-997e-fcd9b4ce2ed0.png)


# Lesson: Nest an Anchor Element within a Paragraph



元素的嵌套就是把一个元素放到另外一个元素里，如把`<a></a>`放到`<p></p>`里，形式如下。

```
<p>Here's a <a href="https://freecodecamp.org"> link to Free Code Camp</a> for you to follow.</p>
```
 

# Lesson: Make Dead Links using the Hash Symbol


可以用哈希符号 `#`，制作死链接。

当你不知道链接地址时，可以用`#`暂时代替链接地址，相当于占位符。HTML的形式如下

```
<a href="#"></a>
```

`<a></a>` 是锚定元素

`href=""` 是链接符号，要链接地址

`#` 是哈希符号，暂时占据链接地址。


# Lesson: Turn an Image into a Link



使用`<a></a>`可以将图片作为链接，只需要将`<img>`潜逃到`<a></a>`中即可，HTML中形式如下

```
<a href="#"><img src="https://bit.ly/fcc-running-cats" alt="Three kittens running towards the camera. "></a>
```

`<a></a>` 是锚定元素

`<img>`是图片元素


# Lesson: Add Alt Text to an Image for Accessibility




# Lesson: Create a Bulleted Unordered List

无序列表，unordered list，或者bullet point-style lists。

在HTML中样式如下：

```
<ul>
  <li>milk</li>
  <li>cheese</li>
</ul>
```
`<ul></ul>` 即unordered lists。

`<li></li>` 即list。

无序列表在浏览器显示形式为

![image](https://user-images.githubusercontent.com/19257507/36623467-fc6295be-193f-11e8-94da-076980b7e454.png)

# Lesson: Create an Ordered List

# Create an Ordered List

有序列表，即ordered lists，或numbered-style lists，按自然数字排序的列表。在HTML中形式如下

```
<ol>
  <li>Dog</li>
  <li>Cat</li>
</ol>
```

`<ol></ol>` 即ordered lists。

`<li></li>` 即lists。

在浏览器中的形式如下
![image](https://user-images.githubusercontent.com/19257507/36624259-d71d7da2-1947-11e8-8883-63ad11078f03.png)

# Lesson: Create a Text Field



创建网页表单，网页表单就是客户填写信息的内容。

Text Field，文本框，在HTML中样式如下：

```
<input  type="text">
```

`<input>`  输入框元素，是自封闭元素。

`type="text"` 输入类型为text。

# Lesson: Add Placeholder Text to a Text Field



为文本输入框加入占位符（Placeholder）。所谓占位符，就是不填入任何东西时，浏览器默认显示的文字。
在HTML的样式如下

```
<input type="text" placeholder="文本">
```
`placeholder="文本"` ，`文本`即浏览器默认出现的文本。


# Lesson: Create a Form Element



建立`form`元素，用户在文本框输入的信息可以传送到服务器上。

在HTML的样式如下

```
<form action="/submit-cat-photo">
  <input type="text" placeholder="cat photo URL">
</form>
```
`<form></form>` ，表明是form的表单元素。

`action="/submit-cat-photo"`，`action`是属性， "/submit-cat-photo"是服务器地址。

# Lesson: Add a Submit Button to a Form



添加`submit`提交按钮到表单中。

在HTML中样式如下

```
<form action="/submit-cat-photo">
  <input type="text" placeholder="cat photo URL">
  <button type="submit">Submit</button>
</form>
```

`<button></button>`表明是按钮元素
`type="submit"`  表明按钮元素类型是submit。

在浏览器中显示如下

![image](https://user-images.githubusercontent.com/19257507/36626665-de4a8712-1971-11e8-829f-eeb27f18e66a.png)


# Lesson: Use HTML5 to Require a Field
# Lesson: Create a Set of Radio Buttons
# Lesson: Create a Set of Checkboxes
# Lesson: Check Radio Buttons and Checkboxes by Default
# Lesson: Nest Many Elements within a Single Div Element
# Lesson: Give a Background Color to a Div Element
# Lesson: Set the ID of an Element
# Lesson: Use an ID Attribute to Style an Element
# Lesson: Adjusting the Padding of an Element
# Lesson: Adjust the Margin of an Element
# Lesson: Add a Negative Margin to an Element
# Lesson: Add Different Padding to Each Side of an Element
# Lesson: Add Different Margins to Each Side of an Element
# Lesson: Use Clockwise Notation to Specify the Padding of an Element
# Lesson: Use Clockwise Notation to Specify the Margin of an Element
# Lesson: Style the HTML Body Element
# Lesson: Inherit Styles from the Body Element
# Lesson: Prioritize One Style Over Another
# Lesson: Override Styles in Subsequent CSS
# Lesson: Override Class Declarations by Styling ID Attributes
# Lesson: Override Class Declarations with Inline Styles

# Lesson: Override All Other Styles by using Important

# Lesson: Use Hex Code for Specific Colors
# Lesson: Use Hex Code to Color Elements White
# Lesson: Use Hex Code to Color Elements Red
# Lesson: Use Hex Code to Color Elements Green
# Lesson: Use Hex Code to Color Elements Blue
# Lesson: Use Hex Code to Mix Colors
# Lesson: Use Hex Code to Color Elements Gray
# Lesson: Use Hex Code for Specific Shades of Gray
# Lesson: Use Abbreviated Hex Code
# Lesson: Use RGB values to Color Elements
# Lesson: Use RGB to Color Elements White
# Lesson: Use RGB to Color Elements Red
# Lesson: Use RGB to Color Elements Green
# Lesson: Use RGB to Color Elements Blue
# Lesson: Use RGB to Mix Colors
# Lesson: Use RGB to Color Elements Gray

