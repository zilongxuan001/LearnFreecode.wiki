1. [Lesson: Learn how Script Tags and Document Ready Work](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#learn-how-script-tags-and-document-ready-work)
2. [Lesson: Target HTML Elements with Selectors Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-html-elements-with-selectors-using-jquery)
3. [Lesson: Target Elements by Class Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-elements-by-class-using-jquery)
4. [Lesson: Target Elements by ID Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-elements-by-id-using-jquery)
5. [Lesson: Delete your jQuery Functions](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#delete-your-jquery-functions)
6. [Lesson: Target the same element with multiple jQuery Selectors](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-the-same-element-with-multiple-jquery-selectors)
7. [Lesson: Remove Classes from an element with jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#remove-classes-from-an-element-with-jquery)
8. [Lesson: Change the CSS of an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#change-the-css-of-an-element-using-jquery)
9. [Lesson: Disable an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#disable-an-element-using-jquery)
10. [Lesson: Change Text Inside an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#change-text-inside-an-element-using-jquery)
11. [Lesson: Remove an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#remove-an-element-using-jquery)
12. [Lesson: Use appendTo to Move Elements with jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#use-appendto-to-move-elements-with-jquery)
13. [Lesson: Clone an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#clone-an-element-using-jquery)
14. [Lesson: Target the Parent of an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#tgaret-the-parent-of-an-element-using-jquery)
15. [Lesson: Target the Children of an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-the-children-of-an-element-using-jquery)
16. [Lesson: Target a Specific Child of an Element Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-a-specific-child-of-an-element-using-jquery)
17. [Lesson: Target Even Numbered Elements Using jQuery](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#target-even-numbered-elements-using-jquery)
18. [Lesson: Use jQuery to Modify the Entire Page](https://github.com/zilongxuan001/LearnFreecode/wiki/FreeCodeCamp:-jQuery#use-jquery-to-modify-the-entire-page)




# Learn how Script Tags and Document Ready Work

##介绍
现在，我们准备学习jQuery，它是最流行的JavaScript工具。不用担心JavaScript，我们会学到的。

## 方法
在开始jQuery前，我们需要在HTML里加点东西。

首先，添加`script`元素到你的页面顶部。你的浏览器会运行`script`元素里的Javascript，包括jQuery。

在`scirpt`元素里面，添加`$(document).ready(function(){});`

我们稍后会学到功能。记住一件很重要的事情，就是只要浏览器加在你的页面，你在功能`function`里的代码，就会运行。

所以，没有`document ready function`, 你的代码在HTML表达前就会运行，这会导致产生bug。

#代码
```

<script>

  $(document).ready(function(){
    
  });

</script>
  

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```
##浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36773362-39dfda6c-1c94-11e8-8fce-beed9b5d5c98.png)

# Target HTML Elements with Selectors Using jQuery 
## 目的

添加第一条jQuery语句。

所有的jQuery功能都以`$`开头。

jQuery经常选择HTML元素作为选择器`selector`，然后作用于该元素。

## 方法

例如，让你的所有的button跳一下，只需要把下列代码加入到`document ready function`

```
$("button") addClass("animated bounce");
```

意思为 $(选择button元素作为选择器) 添加class (class的名称是animated bounce);

注意，我们在后台已经添加了jQuery库和Animate.css库，所以你可以在编辑器里使用。


## 代码

```
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
  });
</script>
```
## 浏览器显示
![2.gif](http://upload-images.jianshu.io/upload_images/10865508-e809e27fdb61e4e5.gif?imageMogr2/auto-orient/strip)

六个按钮会上下跳一下。

# Target Elements by Class Using jQuery

## 介绍
使用jQuery，通过class定位元素。

而#107  是通过HTML元素定位元素。使用`$("button)`选中了button元素，通过`.addClass`功能，添加了上下跳的class `animated bounce`。

`addClass()`的功能，就是你能够添加class到元素中。

这次，选择元素的class作为选择器，为元素添加新的class。

## 方法

选择class。例如，选择``$(.well)`作为选择器，注意`well`是个class，前面要加`.`
添加新的class。将新的class放入`addClass()`里即可。

## 代码
```
<script>
  $(document).ready(function() {
       $(".well").addClass("animated shake");
  });
</script>

```

## 浏览器显示

6个按钮会左右闪动一下。

# Target Elements by ID Using jQuery 

## 介绍
#108 使用元素的class定位元素、

#107  使用元素来定位元素

另外，还能使用id属性来定位元素。

## 方法
选择id。例如`$(#target3)`，注意id`target3`前，要加`#`

## 代码

```
<script>
  $(document).ready(function() {
    $("#target3").addClass("animated fadeOut");
  });
</script>

```

## 浏览器显示
`id=target3`的按钮会消失。


# Delete your jQuery Functions 

删除三个动画，只保留`document ready funciton`


来源：https://www.freecodecamp.org/challenges/delete-your-jquery-functions

# Target the same element with multiple jQuery Selectors

## 介绍
用不同的jQuery选择器定位相同的元素。

##方法
用元素、class和id来定位元素。

##代码
```
<script>
  $(document).ready(function() {
    $("button").addClass("animated");
    $(".btn").addClass("shake");
    $("#target1").addClass("btn-primary");

  });
</script>

```


##浏览器显示
https://www.freecodecamp.org/challenges/target-the-same-element-with-multiple-jquery-selectors


# Remove Classes from an element with jQuery 

## 介绍
你可以用jQuery的`addClass()`功能添加class，也可以用`removeClass()`功能移除class。


## 方法
举例
```
$("#target2").removeClass("btn-default");
```


## 代码

```
<script>
  $(document).ready(function() {
    $("button").addClass("animated bounce");
    $(".well").addClass("animated shake");
    $("#target3").addClass("animated fadeOut");
    $("button").removeClass("btn-default");

  });
</script>

```

## 浏览器显示
添加代码前
![image](https://user-images.githubusercontent.com/19257507/36821546-61f86434-1d2e-11e8-9a38-180fd6725f07.png)

添加代码后
![image](https://user-images.githubusercontent.com/19257507/36821518-4d3deda2-1d2e-11e8-91f2-f9cb338ccd7f.png)

来源：
https://www.freecodecamp.org/challenges/remove-classes-from-an-element-with-jquery

# Change the CSS of an Element Using jQuery

## 介绍
我们可以直接改变一个HTML元素的CSS。

jQuery有一个`.css()`功能，允许你改变一个元素的css。

## 方法

举例，把一个元素改成蓝色。

```
$("#target1").css("color", "blue");
```
意思为，$("选择器").css("属性"，"属性值");

## 代码

```
<script>
  $(document).ready(function() {
    $("#target1").css("color","red");
  });
</script>

```

## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/36821818-d54cd3c4-1d2f-11e8-8024-f39aef6e74a5.png)



来源：
https://www.freecodecamp.org/challenges/change-the-css-of-an-element-using-jquery

# Disable an Element Using jQuery 

## 介绍
你可以用jQuery改变元素的非CSS特性，比如让button失去点击特性。

当button不能点击，就会变成灰色。

## 方法

可以使用`.prop()`功能调整元素特性。
举例
```
$("button").prop("disabled", true);
```

## 代码
```
<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled",true);

  });
</script>

```


## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/36823766-ad3a10b8-1d39-11e8-93fb-4925ba92721d.png)




来源：

https://www.freecodecamp.org/challenges/disable-an-element-using-jquery

# Change Text Inside an Element Using jQuery 

## 介绍
使用jQuery，你可以改变元素开始标签和结束标签之间文本，甚至可以改变HTML标记。

## 方法
jQuery有个`.html()`功能，可以让你在元素中添加HTML标签和文本。该元素中任何先前的内容都会被添加的新内容替代。 

举例如下

```
$("h3").html("<em>jQuery Playground</em>");
```

另外，jQuery还有一个`.text()`功能，可以在不添加标签的情况下改变文本。


## 代码

```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target4").html("<em>#target4</em>")
    $("#target1").text("我的国")
    
  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```


## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36824458-587ded2a-1d3d-11e8-85b4-29e68b87db5f.png)



来源：
https://www.freecodecamp.org/challenges/change-text-inside-an-element-using-jquery

# Remove an Element Using jQuery 

## 介绍
使用jQuery，从页面中移除一个HTML元素。
对比 ：#112 `.reomveClass()`是移除class。
## 方法

jQuery有个功能`.remove()`，可以完全移除HTML元素。


## 代码
```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```


## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36824629-4c269b34-1d3e-11e8-93ca-2f829f2e8bee.png)

来源：
https://www.freecodecamp.org/challenges/remove-an-element-using-jquery

# Use appendTo to Move Elements with jQuery 

## 介绍
让我们把一个元素从`div`移到另一个地方。

## 方法

jQuery有个功能叫`appendTo()`，允许你选择一个元素，并加到另外一个元素里。

举例，把`target4`从右边移到左边，
```
$("#target4").appendTo("#left-well");
```


## 代码
···

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

···



## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/36824908-c41a2808-1d3f-11e8-8eb8-a451e1f48502.png)



来源：
https://www.freecodecamp.org/challenges/use-appendto-to-move-elements-with-jquery



# Clone an Element Using jQuery 

## 介绍
目前，我们已学到的有，移动元素 #117 ，删除元素 #116 ，改变元素 #115 ，改变元素特性 #114 

另外，还可以clone一个元素。

## 方法
jQuery有一个功能`.clone()`，可以clone一个元素。

举例，把`target2`从左边克隆到右边，

```
$("#target2").clone().appendTo("#right-well");
```

这里用了两个功能，`.clone()`和`.appendTo()`，这叫做功能链`function chaining`。

## 练习

现在把`target5`克隆到你的左边。

## 代码

```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    
  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```


## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/36825379-01e532ac-1d42-11e8-8687-2522b119869a.png)


来源：
https://www.freecodecamp.org/challenges/clone-an-element-using-jquery

# Tgaret the Parent of an Element Using jQuery

## 介绍

每个HTML元素都有一个父元素`parent`，可以从父元素中继承`inherits`特性

举例，`h3`元素有父元素`div`，`div`有父元素`body`

通过`.parent()`功能，可以实现通过定位子元素，改变父元素的特性。

## 方法

举例 选择`#left-well`的div，将其父元素的div特性改为红色背景。
$("#left-well").parent().css("background-color", "blue")

$("子元素选择器").parent().css("属性"，“属性值”);

## 练习
把`#target1 `元素的父元素改为红色背景。


## 代码

```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color","red");

  });
</script>

<!-- Only change code above this line. -->

<body>
  <div class="container-fluid">
    <h3 class="text-primary text-center">jQuery Playground</h3>
    <div class="row">
      <div class="col-xs-6">
        <h4>#left-well</h4>
        <div class="well" id="left-well">
          <button class="btn btn-default target" id="target1">#target1</button>
          <button class="btn btn-default target" id="target2">#target2</button>
          <button class="btn btn-default target" id="target3">#target3</button>
        </div>
      </div>
      <div class="col-xs-6">
        <h4>#right-well</h4>
        <div class="well" id="right-well">
          <button class="btn btn-default target" id="target4">#target4</button>
          <button class="btn btn-default target" id="target5">#target5</button>
          <button class="btn btn-default target" id="target6">#target6</button>
        </div>
      </div>
    </div>
  </div>
</body>

```


## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36825877-bb327948-1d44-11e8-9e80-3c0668f24439.png)

来源：
https://www.freecodecamp.org/challenges/target-the-parent-of-an-element-using-jquery

# Target the Children of an Element Using jQuery

## 介绍
如同#119 所有，每个元素都有父元素，同样，每个元素也可能会有子元素。

## 方法
通过`children`功能，可以改变子元素的特性。


## 练习

举例给`#right-well`元素的子元素变成橙色
$("#right-well").children().css("color","orange");

$("父元素选择器").parent().css("属性"，“属性值”);

## 代码

```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color", "red");
    $("#right-well").children().css("color","orange");

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>


```



## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36830001-9775a1ca-1d5c-11e8-855f-2ec7eb20a3cc.png)



来源：
https://www.freecodecamp.org/challenges/target-the-children-of-an-element-using-jquery

# Target a Specific Child of an Element Using jQuery

## 介绍
你可以看到d属性如此方便jQuery选择器定位。但是你不会总是有这么灵巧的id去使用。

怎么办？

幸运的是，jQuery有很多定位元素的技巧。

css选择器`target:nth-child(n)`，可以让你选择class或元素类型中要定位的的某个元素。

## 方法

举例，让每个well的第三个子元素弹跳
$(".target:nth-child(3)").addClass("animated bounce");

## 练习

让你的每个well元素的第二个子元素弹跳。

## 代码
```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color", "red");
    $("#right-well").children().css("color", "orange");
    $(".target:nth-child(2)").addClass("animated bounce");

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```



## 浏览器显示


![image](https://user-images.githubusercontent.com/19257507/36831191-9a6e1eca-1d61-11e8-8037-3439d13cdd14.png)


来源：
https://www.freecodecamp.org/challenges/target-a-specific-child-of-an-element-using-jquery

# Target Even Numbered Elements Using jQuery

## 介绍
我们可以选择奇数或偶数的元素，来改变元素特性。


## 方法

$(".target:even").addClass("新class")
$(".target:odd").addClass("新class")

举例，让所有的奇数元素闪动
$(".target:odd").addClass("animated shake");

注意：jQuery的索引是从0开始，所以选中odd元素其实是选中了偶数元素


## 练习
为偶数的元素添加闪动class。


## 代码
```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color", "red");
    $("#right-well").children().css("color", "orange");
    $("#left-well").children().css("color", "green");
    $(".target:nth-child(2)").addClass("animated bounce");
    $(".target:even").addClass("animated shake");

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```


## 浏览器显示
![image](https://user-images.githubusercontent.com/19257507/36831438-b451c9da-1d62-11e8-96df-c093ca1758d8.png)


来源：
https://www.freecodecamp.org/challenges/target-even-numbered-elements-using-jquery

# Use jQuery to Modify the Entire Page
## 介绍
jQuery可以定位`body`元素。


## 方法

$("body").addClass("animated fadeOut");

## 练习

给body加一个`animated hinge`的class

## 代码

```

<script>
  $(document).ready(function() {
    $("#target1").css("color", "red");
    $("#target1").prop("disabled", true);
    $("#target4").remove();
    $("#target2").appendTo("#right-well");
    $("#target5").clone().appendTo("#left-well");
    $("#target1").parent().css("background-color", "red");
    $("#right-well").children().css("color", "orange");
    $("#left-well").children().css("color", "green");
    $(".target:nth-child(2)").addClass("animated bounce");
    $(".target:even").addClass("animated shake");
    $("body").addClass("animated hinge");

  });
</script>

<!-- Only change code above this line. -->

<div class="container-fluid">
  <h3 class="text-primary text-center">jQuery Playground</h3>
  <div class="row">
    <div class="col-xs-6">
      <h4>#left-well</h4>
      <div class="well" id="left-well">
        <button class="btn btn-default target" id="target1">#target1</button>
        <button class="btn btn-default target" id="target2">#target2</button>
        <button class="btn btn-default target" id="target3">#target3</button>
      </div>
    </div>
    <div class="col-xs-6">
      <h4>#right-well</h4>
      <div class="well" id="right-well">
        <button class="btn btn-default target" id="target4">#target4</button>
        <button class="btn btn-default target" id="target5">#target5</button>
        <button class="btn btn-default target" id="target6">#target6</button>
      </div>
    </div>
  </div>
</div>

```




## 浏览器显示

![image](https://user-images.githubusercontent.com/19257507/36831958-a9415f04-1d64-11e8-8bf2-75d3e1cae6f0.png)

来源：

https://www.freecodecamp.org/challenges/use-jquery-to-modify-the-entire-page

