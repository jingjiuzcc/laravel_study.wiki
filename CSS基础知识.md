# 快速创建语法
`ul>(li>a[href="#"])*3`

# 基本标签属性
`id` `name` `style`

# 选择器
## 通配符选择器

> 穿透性较强，高于继承性

```
* {
}
```

### ID选择器

```
#id值 {
}
```

### 类选择器

```
 .类名 {
    }
```

### 标签指定式选择器

```
标签名.类名 {
}
```

### 后代选择器

```
.class h3 {
}
```

### 并集选择器

```
h1, h2, p {
            color: green;
        }
```

### 子元素选择器

```
div > p {
            color: red;
        }
```

### 属性选择器

```
h1[id] {
            color: red;
        }
```

## 伪类选择器

### love-hate顺序原则

```
:link  ---未被访问过的链接
:hover  ---悬停
:active  ---被激活
:visited  ---被访问过的链接
```
### 拥有键盘输入焦点

```
:focus  
```

### 伪元素控制内容

```
:first-line 内容的第一行
:first-letter 内容的第一个字符
:first-child 选择属于第一个子元素的所有此标签
```

### nth-child

```
//选择偶数
li:nth-child(even) {
            color: skyblue;
        }
        
//选择奇数
li:nth-child(odd) {
            color: skyblue;
        }
        
//自定义(第3, 6, 9...个元素被选中)
li:nth-child(3n) {
            color: skyblue;
        }
```

### 伪元素生成内容

```
:hover 在标签之前生成内容
:after 在标签之后生成内容
```
# 继承性

> 1. 所有字相关的都可以继承
> 2. 格子相关比如边框/外边距/背景等等都不具有继承性
> 3. 行内样式的选择器>ID选择器>类选择器>标签选择器>通配符>继承>浏览器默认样式

# 行内元素与块级元素

> 1. 行内元素不能设置宽高，只有左右边距，不独占一行
> 2. 块级元素可以设置宽高，上下左右都有边距，独占一行

## display属性
```
1. block使元素变为块级元素
2. inline使元素变为行内元素
3. none使元素移除(visibility:hidden可以使元素不显示但不消失)
4. inline-block 行内块元素，可以设置宽高，只有左右边距，不独占一行
```

# 字体Unicode转码
## 可用浏览器console的函数转码

```
escape("微软雅黑")
"%u5FAE%u8F6F%u96C5%u9ED1"
```

# 文本排版

## 控制间距

```
字符间距:  letter-spacing:10px
单词间距:  word-spacing: 10px
```

## line-height

```
行高: 文本顶部 + 文本底部 + 一倍行距
css行高定义: 两行文本之间的基线的距离: 一倍行距 + 文本顶部到文本的基线 + 文本基线到文本的底部
```

## 水平对其方式

```
text-align
```

## 首行缩进

```
text-indent只能设置于块级标签
```

## 空白符处理

```
white-space: normal[满行自动换行] nowrap[不能换行] pre[预格式化]
```

## 自动换行

```
word-break: normal[不打断单词] break-all[单词也换行] keep-all[只能在半角空格或连字符换行]
```