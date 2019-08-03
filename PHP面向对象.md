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


# 工厂模式
1. 通过创建一个工厂类,可以免除多次new对象
```
class Factory
{
    static function createDatabase()
    {
        $db = new Database();

        return $db;
    }
}
```

2. 需要创建对象时，直接调用工厂的静态方法
```
$db = \IMooc\Factory::createDatabase();
```

# 单例模式
1. 设置构造函数为私有方法，这样保证不能从外部创建
```
protected $db;

private function __construct()
    {
    }
```
2. 创建一个获取对象的静态方法，外部创建对象必须通过调用此方法
```
static function getInstance()
    {
        if (isset(self::$db))
        {
            return self::$db;
        } else {
            self::$db = new self();
            return self::$db;

        }
    }
```
3. 与工厂模式结合
```
class Factory
{
    static function createDatabase()
    {
        $db = Database::getInstance();

        return $db;
    }
}
```

# 注册树模式
1.  创建一个注册类
```
<?php
namespace IMooc;

class Register
{
    protected $objects;

    static function set($alias, $object)
    {
        self::$objects[$alias] = $object;
    }

    function _unset($alias)
    {
        unset(self::$objects[$alias]);
    }

    static function get( $name)
    {
        return self::$objects[$name];
    }
}
```

2. 使用工厂模式创建时可以直接讲对象放入注册树
```
<?php

namespace IMooc;

class Factory
{
    static function createDatabase()
    {
        $db = Database::getInstance();

        Register::set('db1', $db);

        return $db;
    }
}
``` 

3. 使用对象时直接从注册树中取出即可
```
$db = \IMooc\Register::get('db1');
```