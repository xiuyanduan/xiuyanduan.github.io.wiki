装饰器背后的主要动机源自Python面向对象编程。装饰品是在函数调用之上的装饰，装饰品语法以@开头，接着是装饰品函数的名字和可选的参数 ，紧跟着装饰器声明的是被修饰的函数和装饰函数的可选参数，看起来会是这样：

```python
@decorator(dec_opt_args)
def func2Bdecorated(func_opt_args):
    :
```