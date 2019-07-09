### transition过渡
```
transition-property: all; 选择过渡的属性
transition-duration: 1s; 过渡持续时间
transition-timing-function: ease-in;  过渡的速度曲线
transition-delay: 0.1s; 等待时间
或者简写
transition: all 1s ease-in 0.1s;
```
#### transition-timing-function属性值
```
linear	规定以相同速度开始至结束的过渡效果（等于 cubic-bezier(0,0,1,1)）。
ease	规定慢速开始，然后变快，然后慢速结束的过渡效果（cubic-bezier(0.25,0.1,0.25,1)）。
ease-in	规定以慢速开始的过渡效果（等于 cubic-bezier(0.42,0,1,1)）。
ease-out	规定以慢速结束的过渡效果（等于 cubic-bezier(0,0,0.58,1)）。
ease-in-out	规定以慢速开始和结束的过渡效果（等于 cubic-bezier(0.42,0,0.58,1)）。
```

### animation动画效果
1. 定义动画名称
```
@keyframes hover {
            0%{width: 100px; height: 100px; border-radius: 50%}
            50%{width: 200px; height: 200px; border-radius: 50%}
            100%{width: 100px; height: 100px; border-radius: 50%}
        }
```
1. 定义动画
```
animation-name: hover; 动画名
animation-duration: 1s; 持续时间
animation-timing-function: ease-in; 播放曲线
animation-iteration-count: infinite; 播放次数
或者简写
animation: hover 1s ease-in infinite;
```

### 变形transform

### 对象阴影box-shadow

### 背景颜色线性渐变linear-gradient

