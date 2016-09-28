# 装饰器定义

装饰器背后的主要动机源自Python面向对象编程。装饰品是在函数调用之上的装饰，装饰品语法以`@`开头，接着是装饰器函数的名字和可选的参数 ，紧跟着装饰器声明的是被修饰的函数和装饰函数的可选参数，看起来会是这样：

```python
@decorator(dec_opt_args)
def func2Bdecorated(func_opt_args):
    :
```

当静态方法和类方法在2.2时被加入到`Python`中的时候，实现方法很笨拙：
```python
class MyClass(object):
    def staticFoo():
        :
    staticFoo = staticmethod(staticFoo)
```

在这个类的声明中，定义了叫`staticFoo()`的方法，现在因为打算让它成为静态方法，省去了它的`self`参数，但`self`参数在标准的类方法中是必需的。接着用`staticmethod()`内建函数来将这个函数“转化”为静态方法，但是在`def staticFoo()`后跟着 `staticFoo=staticmethod(staticFoo)`显得臃肿，使用装饰器，可以用如下代码替换掉上面的
```python
class Myclass(object):
    @staticmethod
    def staticFoo():
        :
```

# 装饰器堆叠

此外，装饰器可以像函数调用一样“堆叠”起来，下例使用了多个装饰器
```python
@deco2
@deco1
def func(arg1,arg2,...):
    pass
```
这和创建一个组合函数是等价的
```python
def func(arg1,arg2,...):
    pass
func = deco2(deco1(func))
```
函数组合用数学来定义就像这样：`(g • f)(x) = g(f(x))`。对于在Python中的一致性：
```python
@g
@f
def foo():
    :
```
与`foo=g(f(foo))`相同

# 有参数和无参数的装饰器

没有参数的情况，一个装饰器如：
```python
@deco
def foo():pass
```
非常地直接，相当于`foo = foo(deco)`
带参数的装饰器`decomaker():`
```python
@decomaker(deco_args)
def foo():pass
```
需要自己返回以函数作为参数的装饰器。`decomaker()`用`deco_args`做了些事并返回函数对象，而该函数对象正是以`foo`作为其参数的装饰器。
```python
foo = decomaker(deco_args)(foo)
```
以下为含有多个装饰器的例子，其中的一个装饰器带有一个参数：
```python
@deco1(deco_arg)
@deco2
def func(): pass
```
等价于
`func = deco1(deco_arg)(deco2(func))`