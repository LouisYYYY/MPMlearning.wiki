打开项目属性   --》 VC++目录     包含文件中添加glfw本文件路径     例如 C:\Users\****\Dropbox\code\code_simulation\glfw-3.2.1
                                库目录添加lib路径        例如C:\Users\****\Dropbox\code\code_simulation\glfw-3.2.1\lib-vc2015

                                连接器 ---》  输入----> 附加依赖项   添加 opengl32.lib;glfw3.lib;   
                                            命令行----》     添加  /SUBSYSTEM:WINDOWS /ENTRY:mainCRTStartup   


执行   2017VS      release  x86/x64   哪个能用用哪个


管理Nuget程序包   里面搜索程序包下载安装

VS路径里面添加  glew里面的dll文件等。。。。z这步具体在网上查查看

# 以上的步骤根据自己环境配置任意尝试
