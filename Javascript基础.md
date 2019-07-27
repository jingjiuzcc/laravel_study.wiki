### HTML的基础事件
1.  onmouseover、onmouseout表示JS事件的鼠标移入鼠标移出
2. document.getElementById('id') JS中选择HTML的ID元素
```
<input type="checkbox" onmouseover="document.getElementById('div1').style.display='block';"
       onmouseout="document.getElementById('div1').style.display='none';">
```
### JS的函数
```
<script>
   function 函数名(){
        代码;
    }
</script>
```

### 为a链接添加JS
```
<a href="javascript:">链接</a> 留空则代表链接不跳转
```

### 唯一例外,JS修改class时需写成className
```
<script>
    function toRed() {
        var oDiv = document.getElementById('div1');
        oDiv.className = 'box';
    }
</script>
```

### 两种操作属性的方法
1. 以.号后跟属性名 如：`oTxt.value = '大大'`
2. 方括号内加属性名(一般用于变量传参时) 如：`oTxt['value'] = '大大'`

### 提取行间事件,(如写在head头里需加window.onload)
```
<script>
    var oBtn = document.getElementById('btn1');
    
    oBtn.onclick = function () {
        alert('a');
    };
</script>
```

### this代表当前发生事件的元素
`this.className = 'active';`

### innerHTML代表元素的内容(可以识别HTML代码)
```
oBtn.onclick = function () {
                oDiv.innerHTML = oTxt.value;
            }
```

### 字符串转数字
```
parseInt() 转成整数
parseFloat() 转成浮点数
```




