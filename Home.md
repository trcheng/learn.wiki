# cs231n笔记

## 1 python numpy [课程教程](http://cs231n.github.io/python-numpy-tutorial/)
### python 语法糖和列表生成器
列表生成器是一种重要的语法糖;    
其他常用语法糖：    
`y=x1 if c else x2   
with open('/path/to/file', 'r') as f:  
装饰器和生成器
`  
列表生成器语法(可以生成列表，字典，元组和集合)：  
[f(x) for x in interable]
[f(x) for x in interable if c] 带过滤器的列表生成器
[(x, y) for x in L1 for y in L2] 迭代嵌套，对于每一个x,L2都需要便利一遍，如图是将计算L1和L2的全排序

* 实例1：把一个列表中所有的字符串转换成小写，非字符串元素原样保留  *  
 
`
L=['True',10,'oh',7]  
y=[x.lower() if isinstance(x,str) else x for x in L]  
` 
* 使用列表生成器生成字典 
nums = [0, 1, 2, 3, 4]
even_num_to_square = {x: x ** 2 for x in nums if x % 2 == 0}
print(even_num_to_square)  # Prints "{0: 0, 2: 4, 4: 16}"  
* 关于集合的循环  
animals = {'cat', 'dog', 'fish'}
for idx, animal in enumerate(animals):
    print('#%d: %s' % (idx + 1, animal)) #可显示元素id

对于大部分需求来讲，使用列表生成式和使用高阶函数都能实现。但是map()和filter()等一些高阶函数在Python3中的返回值类型变成了Iteraotr（迭代器）对象（在Python2中的返回值类型为list），这对于那些元素数量很大或无限的可迭代对象来说显然是更合适的，因为可以避免不必要的内存空间浪费。Python之列表生成式、生成器、可迭代对象与迭代器详细区别，详见[Python之列表生成式、生成器、可迭代对象与迭代器](http://www.cnblogs.com/yyds/p/6281453.html)  


