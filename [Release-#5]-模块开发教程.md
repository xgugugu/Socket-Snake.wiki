**通用开发步骤：**
1. 下载模块模板（模块模板见[此处](https://github.com/xgugugu/Socket-Snake/blob/main/Sample%20Mod.cpp)）
2. 对模板进行一系列添改
3. 编译后发布

**模板接口详解：**

在`extern "C" {`后的内容为接口部分。

我们目前提供了3个函数接口，分别为：

- 接口`void mod_main(void)`：在模块被加载后即刻运行
- 接口`string edit_display(string, int)`：在对玩家生成的显示信息生成后运行，参数：显示内容字符串、玩家ID，返回值为修改后的字符串
- 接口`void read_keydown(string, int)`：在对玩家发送的按键信息接收到后运行，参数：接受按键信息字符串、玩家ID

5个数据接口，分别为：

- 接口`vector<SOCKET> *sock`：一个指向服务端代码中变量`snake::sock`的指针
- 接口`vector<Snake> *snake`：一个指向服务端代码中变量`snake::s`的指针
- 接口`vector<Snake> *food`：一个指向服务端代码中变量`snake::f`的指针
- 接口`vector<Snake> *snake_color`：一个指向服务端代码中变量`snake::c`的指针
- 接口`vector<Snake> *snake_name`：一个指向服务端代码中变量`snake::n`的指针

指针指向变量详细说明参见服务端代码注释

**注意事项：**

如何编译：

1. Dev-C++用户请在`工具->编译选项`中勾选`编译时加入以下参数`，并在其下方编辑框中输入` -shared `
2. 点击编译（不要点击编译运行），如果没有提示`undefined reference to 'WinMain@16'`错误，并且编译后生成的可执行文件（*.exe）无法直接运行，就可以基本说明编译成功
- 其余IDE请自行百度搜索`XX IDE如何编译DLL`

关于指针访问：

- 指针访问需要使用间接寻址运算符`*`，如访问`snake`的成员函数`size()`使用`(*snake).size()`，访问`snake`下标为0的成员使用`(*snake_name)[0]`
- 修改指针指向的数据后，其余模块及服务端内的同一数据将同步修改
- 参见：[https://www.runoob.com/cplusplus/cpp-pointers.html](https://www.runoob.com/cplusplus/cpp-pointers.html)

关于下标起始点：

- 接口函数提供的玩家ID从1开始
- 接口`vector<SOCKET> *sock`的下标从1开始
- 接口`vector<Snake> *snake`、`vector<Snake> *food`、`vector<Snake> *snake_color`、`vector<Snake> *snake_name`的下标从0开始

**使用示例：**

实现在服务端内每1秒输出当前服务端玩家数：

在`extern "C" { ... }`中加入：

	DLL void mod_main() {
		while (1) {
			cout << "当前玩家数：" << (*snake).size() << endl;
			Sleep(1000);
		}
	}


实现在客户端显示玩家按键信息：

在`//内部使用的变量、函数、类定义区`后加入

	string key = "";

在`extern "C" { ... }`中加入：

	DLL string edit_display(string str, int id) { 
		return str + "\n|2>Welcome \"" + (*snake_name)[id - 1] + "\"，您按了\"" + key + "\"";
	}
	DLL void read_keydown(string input, int id) { 
		key = input;
	}