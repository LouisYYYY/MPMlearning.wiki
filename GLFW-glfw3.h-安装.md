打开项目属性   --》 VC++目录     包含文件中添加glfw本文件路径     例如 C:\Users\****\Dropbox\code\code_simulation\glfw-3.2.1
                                库目录添加lib路径        例如C:\Users\****\Dropbox\code\code_simulation\glfw-3.2.1\lib-vc2015

                                连接器 ---》  输入----> 附加依赖项   添加 opengl32.lib;glfw3.lib;   
                                            命令行----》     添加  /SUBSYSTEM:WINDOWS /ENTRY:mainCRTStartup   


执行   2017VS      release  x86/x64   哪个能用用哪个


管理Nuget程序包   里面搜索程序包下载安装

VS路径里面添加  glew里面的dll文件等。。。。z这步具体在网上查查看

# 以上的步骤根据自己环境配置任意尝试


**其实还可以直接下载源代码，工程项目中有下载好的GLFW库，引用.h 文件的时候，直接调用路径，注意路径可能在不同的文件夹，调用的时候../../include/的写法也是经常有的，根据系统提示引用也可以，但是该方法不能保证该引用库一定可以用，容易丢失    ** 
