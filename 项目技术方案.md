## <font face="微软雅黑">.NET项目技术方案</font> [markdown语法](https://www.jianshu.com/p/40ba812dd973)
### <font face="微软雅黑">日志</font>
  * [Log4Net](http://logging.apache.org/log4net/)
  * [NLog](https://nlog-project.org/)
### 反编译工具
 * [JustDecompile](https://github.com/telerik/justdecompileengine/)：开源、免费。支持插件，与Visual Studio 集成
   * [JustDecompile](https://www.telerik.com/blogs/justdecompile-engine-becomes-open-source) 
 * [Reflector](http://www.17ky.net/tool/17.html)：最新版收费
 * ILSpy：ILspy是一款非常优秀的.net平台反编译软件。软件本身是C#程序，是一款开源软件
 * [de4dot](http://www.17ky.net/soft/319.html)：de4dot是一款C#编写的基于GPLv3协议的一个开源的.net反混淆脱壳工具，是目前.net下非常不错的一款反编译工具。支持Dotfuscator，.NET Reactor，MaxtoCode,SmartAssembly,Xenocode等10多个反混淆工具。
 * dotPeek：JetBrains dotPeek 是JetBrains公司发布的一款免费的.NET反编译器。反编译来源生成项目之后，用户不需要离开dotPeek就能够浏览项目文件
 * .Net脱壳工具NETUnpack：脱壳工具NETUnpack，可以脱去DotNetReactor等加的壳，非常强悍
 * .Net查壳工具DotNet Id：DotNet Id是一款net的查壳工具。DotNet Id官方最新版可以查是哪些软件保护加密或混淆处理的：MaxToCode .Net Reactor Rustemsoft Skater Goliath Obfuscator PE Compact Spices Obfuscator Themida   Dotfuscator Xenocode Smart Assembly CliSecure   Phoenix Protector CodeVeil。
### PC端打包工具
 * [NSIS](https://nsis.sourceforge.io/Download)：（Nullsoft Scriptable Install System）是一个开源的 Windows 系统下安装程序制作程序。它提供了安装、卸载、系统设置、文件解压缩等功能。这如其名字所指出的那样，NSIS 是通过它的脚本语言来描述安装程序的行为和逻辑的。NSIS 的脚本语言和通常的编程语言有类似的结构和语法，但它是为安装程序这类应用所设计的
    * [示例1](https://www.cnblogs.com/zzllily/category/822621.html)
 * [Advanced Installer](https://www.advancedinstaller.com/)：是一款强大而易于使用的 Windows Installer创作工具，使开发人员和系统管理员能够轻松构建可靠的MSI软件包，安装、更新和配置产品更加安全和可靠
   * [示例1](https://www.cnblogs.com/liuyoung/p/8158070.html)
   * [示例2](https://www.cnblogs.com/dzw2017/p/6651062.html)
 * Setup Factory：是一款软件安装工具。通过在界面中鼠标点击软件文件和目录直观添加到目录中。Setup Factory支持创建一个安装文件包或一个单独的setup.exe文件，生成文件可以运行于任意版本的windows中，包括95到windows 7及其以上版本，能通过网站下载、CD-ROM, DVD-ROM刻录和局域网进行发布
   * [示例1](https://www.cnblogs.com/wuhuacong/p/6101853.html)
   * [示例2](https://www.cnblogs.com/SavionZhang/p/4106338.html)
 * [WiX](http://wixtoolset.org/)：Windows Installer XML (WiX) 平台是一组工具与规范，使您能够创建 Microsoft Windows Installer 数据库文件（MSI 和 MSM）。WiX 工具承袭了根据源代码创建可执行文件所使用的传统编译和链接模型。WiX 的源代码是使用 XML 文件编写的。WiX 源代码经过预处理、编译与链接，以创建 Windows Installer 数据库。
   * [示例1](https://www.cnblogs.com/stoneniqiu/category/522235.html)
### [内存性能分析](https://blog.csdn.net/zuozewei/article/details/80222211)
 * dotTrace Memory：JetBrains公司产品，收费
 * Net Memory Profiler：SciTech公司产品，收费
 * ANTS Memory Profiler：RedGate公司产品，收费
### 免费天气预报接口
  * [接口1](https://www.tianqiapi.com/?action=doc)
  * [接口2](http://www.webxml.com.cn/WebServices/WeatherWebService.asmx?wsd)
  
### 多线程
  * [多线程一](https://blog.gkarch.com/topic/threading.html)
