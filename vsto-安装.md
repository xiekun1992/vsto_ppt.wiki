vsto插件安装
---
以Office 2013为例，本人使用的是vs2017，

vsto开发依赖.netframework运行时和vsto运行时，安装vsto插件时要确保安装了对应的.netframework和vsto运行时版本，

vsto插件的安装位置如PPT插件会安装在`C:\Users\用户名\AppData\Local\Apps\2.0`，

同时会写入注册表

`HKCU\Software\Microsoft\Office\PowerPoint\Addins\插件名`[详情](https://docs.microsoft.com/en-us/visualstudio/vsto/registry-entries-for-vsto-add-ins?view=vs-2019)，

`HKCU\Software\Microsoft\VSTA\Solutions\`下有插件的描述信息，

`HKCU\Software\Microsoft\VSTO\Security\Inclusion\`下有插件对应的公钥，

`HKCU\Software\Microsoft\VSTO\Security\SolutionMetadata\`下有插件的描述信息


vsto运行时安装
---
64位操作系统vsto运行时安装位置`C:\Program Files (x86)\Common Files\microsoft shared\VSTO\10.0`，

32位操作系统vsto运行时安装位置`C:\Program Files\Common Files\microsoft shared\VSTO\10.0`，

32位操作系统注册表项`HKLM\SOFTWARE\Microsoft\VSTO Runtime Setup\`，

64位操作系统注册表项`SOFTWARE\Wow6432Node\Microsoft\VSTO Runtime Setup\`，


插件安装时会使用VSTOInstaller.exe安装，双击VSTOInstaller.exe可以查看vsto运行时的版本

![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/2.png?raw=true)

vsto运行时版本低也会导致插件安装不了，默认Office安装的时候会自动安装vsto运行时，如图：

![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/6.png?raw=true)


通过vsto运行时安装卸载插件
---
安装/更新`%programfiles%\Common Files\microsoft shared\VSTO\10.0\VSTOInstaller.exe /i 插件位置\插件名.vsto`

卸载`%programfiles%\Common Files\microsoft shared\VSTO\10.0\VSTOInstaller.exe /u 插件位置\插件名.vsto`