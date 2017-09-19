一.python环境的搭建
 1.Linux系统下搭建Python
 1.1 检查Python
     打开终端命令窗口，输入
     $python (或python3)

 1.2 安装文本编辑器
     $sudo apt-get install geany

 1.3 安装Sublime Text编辑器
     ①.查看Python安装路径
     $ type -a python3
     python3 is /usr/local/bin/python3

     ②.启动Sublime Text， 并选择菜单Tools -> Build System->  New Build System， 这将打开一个新的配置文件。 删除其中的所有内容， 再输入如下内容：
     {
       "cmd": ["/usr/local/bin/python3", "-u", "$file"],
     }
      将这个配置文件命名为Python3.sublime-build， 并将其保存到默认目录——你选择菜单Save时Sublime Text打开的目录。

     ③.编写py代码，File-> New File,保存为hello_world.py
      print("Hello Python world!")
      Tools -> Build或按Ctrl + B来运行程序。如果你对Sublime Text进行了配置， 使其使用的命令不是python ， 请选择菜单Tools ->
      BuildSystem， 再选择Python 3。 这将把Python 3设置为默认使用的Python版本； 此后， 你就可选择菜单Tools->
      Build或按Command+ B来运行程序了。
      Sublime Text窗口底部将出现一个终端屏幕， 其中包含如下输出：



 1.4  在终端执行Python程序
     Python hello_world.py
