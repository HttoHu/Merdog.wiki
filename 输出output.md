# 输出
我们添加一些内容
```c++
program main
{
	std.cout('Hello World');
}.
```
* 字符串： 由引号括起来的一串字符。(注意在merdog中字符串是用单引号括起来的，在其它大部分语言比如C++/C/Java/C#， 字符串是用双引号)
* 语句，一个语句就像一个指令，语句总是以分号结束.
* 转义序列符号：编程语言中有特殊意义的符号标记。

     std.cout的功能是显示字符串到屏幕上，这一句的意思便是在屏幕上显示Hello World, 你可以在你屏幕上显示你想输出的字符，但是有一些字符是不支持的。可以参考ASCII字符码。注意有一些特殊的字符需要用转义字符序列来实现，比如你不能直接跨行，如果你直接在字符串里面跨行就把这个语句截断了，解释器将无法正常解释，你会得到一个报错。正确的方式应该是使用转义字符
merdog支持以下的转义字符

\n 跨行 \t 水平制表符
```c++
program main
{
    std.cout('Hello World\n I am Mr. Fang');
}.
```
结果：
**Hello World**
**I am Mr. Fang**
注意，重复使用print语句不能实现跨行


```c++
program main
{
	std.cout(‘Hello World’); 
	std.cout(‘I am Mr. Fang);
}.
```
结果
**Hello WorldI am Mr. Fang**
排版是相当糟糕的，所以我们还需要熟悉一番转移序列
