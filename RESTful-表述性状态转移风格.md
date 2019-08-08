> REST英文全拼：Representational State Transfer 

*  面向资源编程
* 资源指的就是一类数据
* 产品表->就是产品资源
* 最重要的是如何表示一个资源
* 地址即资源

## 例子
```
http://api.demo.com/users   ->  所有的用户数据
http://api.demo.com/products   ->  所有的产品数据
http://api.demo.com/products/iphone   ->  特指iPhone这个商品
http://api.demo.com/users/1/articles   ->  
```

* 对于资源我们的代码可能的操作只有增删改查
* 在HTTP协议中对每一个请求URL都会有不同的谓词GET/POST/PUT/PATCH/DELETE





