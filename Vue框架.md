# 前端Vue工程化

* Vue.js

  > Vue.js是目前最火的一个前端框架，React是最流行的前端框架(React除了开发网站，还可以开发手机App。Vue需要借助于Weex)

* 前端三大主流框架

    1. Angular.js
    2. React.js
    3. Vue.js
    
* 开发思想

    * 后端MVC
    * 前端MVVM(数据的双向数据绑定由VM提供)
      1. M：保存每个页面中单独的数据
      2. VM：调度者，分割了M和V
      3. V：就是每个页面中的HTML结构

# Vue入门语法

* v-cloak

  > 网速过慢时防止页面显示未编译的 Mustache 标签,即闪烁问题

  ```css
  <!-- CSS -->
  [v-cloak] {
    display: none;
  }
  ```

  ```html
  <!-- HTML -->
  <div v-cloak>
    {{ message }}
  </div>
  ```

* v-text

  > 与{{ msg }}效果相同，区别是没有闪烁问题，且会覆盖元素中内容

* v-html

  > 可以输入html，v-text与{{ msg }}(插值表达式)则会将内容转意输出

* v-bind:

  > 提供属性绑定的功能，也可以简写成 :要绑定的属性

  ```html
  <!-- HTML -->
  <img v-bind:src="imageSrc">
  <button v-bind:[key]="value"></button>
  ```

* v-on:

  > 提供事件绑定功能，也可以简写成 @c

  ```
  例如:
  v-on:click="show" or #click="show"
  或者
  v-on:mouseover="show"
  methods: {
              show: function () {
                  alert('Hello')
              }
          }
  ```

# 简单实例

* 跑马灯效果

  ```php+HTML
  <input type="button" value="浪起来" @click="lang">
  <input type="button" value="低调" @click="stop">
  
   data: {
              msg: '猥琐发育，别浪~~!',
              intervalId: null,
          },
          methods: {
              lang(){
                  // console.log(this.msg);
                  if (this.intervalId != null) return;
                  this.intervalId= setInterval(() => {
                      var start = this.msg.substring(0, 1);
                      var end = this.msg.substring(1);
                      this.msg = end + start;
                  }, 400)
              },
              stop(){
                  clearInterval(this.intervalId);
                  this.msg = '猥琐发育，别浪~~!';
                  this.intervalId = null;
              }
          }
  ```

  

# 事件修饰符介绍

* .stop

  > 阻止事件冒泡@click.stop

  ```html
  <div class="inner" @click="div1Handler">
          <input type="button" value="戳他" @click.stop="btnHandler">
      </div>
  ```

* .prevent

  > 阻止默认事件

  ```html
      <a href="http://www.baidu.com" @click.prevent="linkClick">有问题，找百度</a>
  
  ```

* .capture

  > 使用事件捕获模式

  ```html
  <!-- 顺序改变为div->input -->
  <div class="inner" @click.capture="div1Handler">
          <input type="button" value="戳他" @click="btnHandler">
  </div>
  ```

  

* .self

  > 只当事件在该元素本身触发时才触发回调

  ```html
  <div class="inner" @click.self="div1Handler">
          <input type="button" value="戳他" @click="btnHandler">
      </div>
  ```

  

* .once

  > 事件只触发一次

  ```html
  <!-- 第二次点击时还是会跳转 -->
  <a href="http://www.baidu.com" @click.prevent.once="linkClick">有问题，找百度</a>
  
  ```

  

# Vue的双向数据绑定

* v-model

  > Vue中唯一的一个双向数据绑定的指定,只能运用在表单元素中

  ```html
      <input type="text" v-model="msg" style="width: 100%">
  
  ```

  

# Vue中的样式

## class样式

1. 数组

   ```html
       <h1 :class="['thin', 'italic', 'red']">这是一个很大很大的H1,大到你无法想象！！！</h1>
   
   ```

2. 数组中使用三元表达式

   ```html
       <h1 :class="['thin', 'italic', flag?'active':'']">这是一个很大很大的H1,大到你无法想象！！！</h1>
   
   ```

   

3. 在数组中使用对象

   ```html
       <h1 :class="['thin', 'italic', {'active':flag}]">这是一个很大很大的H1,大到你无法想象！！！</h1>
   
   ```

   

4. 直接使用对象

   ```html
       <h1 :class="{red:true, thin:false, italic:false, active:false}">这是一个很大很大的H1,大到你无法想象！！！</h1>
   ```
    *或者*
   
   ```html
    <h1 :class="classObj">这是一个很大很大的H1,大到你无法想象！！！</h1>
   data: {
               classObj: {red:true, thin:false, italic:false, active:false},
           },
   ```
```
   
   

## 使用内联样式style

1. 通过对象

   ```html
       <h1 :style="styleObj">这是一个H1</h1>
   data: {
               styleObj: {color: 'red', 'font-weight': 200},
           }
```

   

2. 通过数组，引用多个对象

   ```html
       <h1 :style="[styleObj, styleObj2]">这是一个H1</h1>
   
   data: {
               styleObj: {color: 'red'},
               styleObj2: {'font-weight': 200},
           }
   ```

   

# Vue的循环

## v-for指令

> 使用v-for循环是最好加入:key属性。（只接受string/number）它也可以用于强制替换元素/组件而不是重复使用它。当你遇到如下场景时它可能会很有用：
>
> - 完整地触发组件的生命周期钩子
> - 触发过渡

1. 循环普通数组

   ```html
       <p v-for="(item, i) in list">{{ item}}-{{i}}</p>
   
   data: {
               list: ['a', 'b', 'c', 'b', 'e', 'f']
           }
   ```

   

2. 循环对象数组

   ```html
   <p v-for="(user, i) in list">{{ user.id}} --- {{user.name}} ---索引: {{i}}</p>
   
   data: {
               list: [
                   {id:1, name: 'zs1'},
                   {id:2, name: 'zs2'},
                   {id:3, name: 'zs3'},
                   {id:4, name: 'zs4'},
               ]
           }
   
   ```

   

3. 循环对象(也可以第三项加上索引)

   ```html
       <p v-for="(val, key) in user">{{ val }} --- {{ key }}</p>
   
   data: {
               user: {
                   id: 1,
                   name: '托尼·诗达克',
                   gender: '男'
               }
           }
   ```

4. 迭代数次(v-for中迭代从1开始)

   ```html
       <p v-for="count in 10">这是第 {{count}} 次循环</p>
   
   ```

# Vue的v-if和v-show

```html
<input type="button" value="toggle" @click="flag= !flag">
<h3 v-if="flag">这是用v-if控制的元素</h3>
<h3 v-show="flag">这是用v-show控制的元素</h3>
```

1. v-if的特点，每次都会重新删除或创建元素。切换性能消耗较高。
2. v-show的特点，每次不会重新进行DOM的删除和创建操作，只影响display:none样式。初始渲染性能消耗较高。

# Vue的过滤器

> {{ name | 过滤器的名称 }}
>
> Vue.filter('过滤器的名称', function(data){
>
> return data + '123';
>
> })
>
> 调用过滤器的时候，采用就近原则，名称一样，优先调用局部

* 全局过滤器

```vue
    <p>{{ msg | msgFormat('疯狂')}}</p>

Vue.filter('msgFormat', function (data, arg) {
        return data.replace(/单纯/g, arg);
    });
```

* 局部过滤器

```vue
methods: {}
filters: { ... }
```

# 键盘

* 自定义全局按键修饰符

  ```vue
  Vue.config.keyCodes.f2 = 113
  ```

* 绑定键盘事件

  ```html
  <input type="text" class="form-control" id="inputPassword2" v-model="name" @keyup.f2="add">
  ```

  

# 自定义指令

> 全局用单数，局部用复数

```html
定义一个v-focus指令
<input type="text" class="form-control" id="inputPassword3" v-model="keywords" v-focus>

Vue.directive('focus', {
        bind: function (el) {
        },
        inserted: function (el) {
            el.focus()
        },
        updated: function (el) {
        }
    });

```

# Vue的生命周期

![生命周期](https://cn.vuejs.org/images/lifecycle.png)





* 创建阶段

  > 有四个生命周期函数

  1. beforeCreate()

  2. create()

  3. beforeMount()

  4. mounted()

     ```
     beforeCreate(){
                 console.log('beforeCreate,现在还不能调用data和methods');
             },
             created(){
                 console.log('created,现在可以调用data和methods:');
                 console.log(this.msg);
                 this.show()
             },
             beforeMount(){
                  console.log(document.getElementById('h3').innerText);
                 console.log('beforeMount,现在模板已经在内存中编译好了，尚未挂载到页面中去');
             },
             mounted(){
                 console.log('mounted,现在模板已经真实的挂载到页面中去');
             }
     ```

     

* 运行阶段

  > 此阶段只有2个生命周期函数

  1. beforeUpdate

  2. updated

     ```
     beforeUpdate(){
                 console.log('beforeUpdate,修改才会触发');
                 console.log('界面上元素的内容：'+document.getElementById('h3').innerText);//此时页面数据是旧的
                 console.log('data中的msg数据是：'+this.msg);//data中的数据已被更新
             },
             updated(){
                 console.log('updated,修改才会触发');
                 console.log('界面上元素的内容：'+document.getElementById('h3').innerText);//此时页面数据已被更新
                 console.log('data中的msg数据是：'+this.msg);//data中的数据已被更新
             }
     ```

     

* 销毁阶段

  > 此阶段有两个生命周期函数

  1. beforeDestroy(此时data和methods以及过滤器、指令都处于可用状态)
  2. destroyed(此时组件已被完全销毁，data和methods以及过滤器、指令都不可用)

