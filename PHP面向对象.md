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

### PSR-0规范
1. 命名空间必须与绝对路径一致
2. 类名首字母必须大写
3. 除入口文件外，其他“.php”必须只有一个类

## 有关PHP的数据结构
#### PHP的栈
```
$stack = new SplStack;
$stack->push("data1\n");
$stack->push("data2\n");

echo $stack->pop();
echo $stack->pop();
```
#### PHP的队列
```
$queue = new SplQueue();

$queue->enqueue("data1\n");
$queue->enqueue("data2\n");

echo $queue->dequeue();
echo $queue->dequeue();
```
#### PHP的堆
```
$heap = new SplMinHeap();

$heap->insert("data1\n");
$heap->insert("data2\n");

echo $heap->extract();
echo $heap->extract();
```
#### PHP固定长度的数组
```
$array = new SplFixedArray(10);

$array[0] = 123;
$array[9] = 1234;

var_dump($array);
```
## PHP的魔术方法
1. __get与__set方法
```
function __set($name, $value)
    {
        $this->array[$name] = $value;

    }

    function __get($name)
    {
        var_dump(__METHOD__);
        return $this->array[$name];
    }
```

2. __call与__callStatic方法
```
function __call($name, $arguments)
    {
        // TODO: Implement __call() method.
        var_dump($name, $arguments);

        return "magic function\n";
    }

    static function __callStatic($name, $arguments)
    {
        // TODO: Implement __callStatic() method.
        var_dump($name, $arguments);
        return "magic function\n";
    }
```
3.  __toString方法（被当成字符串时调用）
```
function __toString()
    {
        // TODO: Implement __toString() method.
        return "magic function\n";
    }
```

4. __invoke方法(被当成函数时调用)
```
function __invoke()
    {
        return "invoke";
    }
```
