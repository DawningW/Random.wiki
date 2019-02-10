# 自定义伪随机算法
本教程将会指导你如何为本应用编写自定义伪随机算法
***
1. 以一个简单的名单(见下图)为例,将其导入本应用
![2-1](https://raw.githubusercontent.com/DawningW/Random/master/doc/2-1.png)
2. 点击菜单中的随机算法,开启伪随机算法并在下面的输入框中输入用JavaScript脚本语言编写的代码
```javascript
/*
参数列表:
list: 集合元素数组
range: 随机数的范围[0, range)
result: 原结果
返回值: 整型变量 新结果
注意: 必须返回一个属于[0, range)的整数,否则会闪退
*/
function generate(list, range, result)
{
    // 你在输入框中输入的代码会被自动插入到这里
}
```
2. 下面随便写了一小段用于测试(见下图)
![2-2](https://raw.githubusercontent.com/DawningW/Random/master/doc/2-2.png)
3. 在1.7版本中加入了代码高亮,但支持不是很好,且仍不支持换行和语法检查,如果你需要这些功能,可以使用其他文本编辑器编辑`Random/random.js`(默认文件夹的名字已在1.7版本中更换),并重新启动应用(见下图,这里使用的是ES文件浏览器自带的文本编辑器,但是推荐使用QuickEdit)
![2-3](https://raw.githubusercontent.com/DawningW/Random/master/doc/2-3.png)
4. 可以测试一下你的代码了,如果闪退,请检查你的代码

*这回叫不到小陈同学了吧,以后说不定还会推出分组系统*