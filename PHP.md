### 自动加载

1. 唯一一个定义在类外的魔术方法(基本废弃)
```
function __autoload($class)
{
   require __DIR__.'/'.$class.'.php';
}
```

2. 新增spl_autoload_register函数(可以定义多个autoload函数，不会冲突)
```
<?php
spl_autoload_register('autoload1');
spl_autoload_register('autoload2');

Test1::test();
Test2::test();

function autoload1($class)
{
    require __DIR__.'/'.$class.'.php';
}

function autoload2($class)
{
    require __DIR__.'/'.$class.'.php';
}
```