***

#  Create a Set of Radio Buttons



Radio Buttons，即单选按钮

在HTML中样式如下

```
<form action="/submit-cat-photo">
  <input type="text" placeholder="cat photo URL" required>
  <button type="submit">Submit</button>
  <label><input type="radio" name="indoor-outdoor">indoor</label>
  <label><input type="radio" name="indoor-outdoor">outdoor</label>
</form>
```
`<label></label>` ，单选按钮必须内嵌在`label`元素中

`<input>`，radio必须放在input中。

`<input type="radio" name="indoor-outdoor">`，type类型为radio，单选按钮的name必须一致。

在浏览器中显示如下

![image](https://user-images.githubusercontent.com/19257507/36626918-1d6d6dd4-1976-11e8-94ba-a39b93196ee9.png)




***