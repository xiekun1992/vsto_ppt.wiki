---
vsto开发时由于office操作使用的是com组件，ppt的相关操作应当切换到主线程中执行，否则会偶尔报错

---
在ppt中使用自定义windows协议打开应用程序时，如果安装了腾讯管家：
1. 被调用的程序没有数字签名，则会被管家用浏览器打开自定义协议，可以手动关闭管家解决或者给程序签名
2. 被调用的程序有数字签名，则工作正常

360杀毒和金山毒霸中未发现该情况

---
win10教育版 office2007启动插件在COM加载项的菜单里提示`插件加载提示未加载。加载COM加载项时出现运行错误。`

通过命令行执行CasPol.exe -u -ag All_Code -url "E:\Program Files (x86)\Default Company Name\AddIn\*" FullTrust -n "<name>"即可，可能会提示安装.netframework3.5，[相关链接](https://docs.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2008/zdc263t0(v=vs.90))

---
`System.InvalidCastException: 无法将类型为“System.__ComObject”的 COM 对象强制转换为接口类型“Microsoft.Office.Interop.PowerPoint._Application”。此操作失败的原因是对 IID 为“{91493442-5A91-11CF-8700-00AA0060263B}”的接口的 COM 组件调用 QueryInterface 因以下错误而失败: 加载类型库/DLL 时出错。 (异常来自 HRESULT:0x80029C4A (TYPE_E_CANTLOADLIBRARY))。`

可能是由于卸载高版本office后，注册表还有残留导致，[解决办法](https://social.technet.microsoft.com/wiki/contents/articles/18919.c-ppt-to-pdf-unable-to-cast-com-object-of-type-microsoft-office-interop-powerpoint-applicationclass-to-interface-type-microsoft-office-interop-powerpoint-application.aspx)，[其他情况](https://www.cnblogs.com/tianshuilv/p/3529670.html?utm_source=tuicool)。~~国内的软件可能会受到wps的影响，可以先安装wps再用wps的卸载程序卸载wps，然后清理注册表，再尝试office修复~~

如果是插件开发的话，应该是跨线程调用访问了UI层，比如计时器线程或者网络线程，解决办法就是切换到主线程执行UI相关的操作（比如：查询属性、调用方法）。

采用winform消息机制处理线程切换（无需引入额外dll），在低版本office2010、2007中不能使用`ActionEx`，因为依旧报错，用`FuncEx<T>`带返回值的方式即可。
```C#
public class Dispather: Form
{
  ......
  public void ActionEx(Action method)
  {
      if (this.InvokeRequired)
      {
          this.Invoke(method);
      }
      method.DynamicInvoke();
  }
  public T FuncEx<T>(Func<T> method)
  {
      if (this.InvokeRequired)
      {
          return (T)this.Invoke(method);
      }
      return (T)method.DynamicInvoke();
  }
  ......
}
```


---
ppt打开自定义链接出现下图问题

![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/17.png?raw=true)

同时，ppt打开http链接出现下图问题

![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/18.png?raw=true)

以及有时候出现从Office链接启动自定义windows协议自动打开浏览器的情况

先关闭杀毒软件，再在系统设置默认程序中重置一下默认IE浏览器（或者edge浏览器）即可，[其他方式](https://www.timeatlas.com/outlook-hyperlinks-fail-to-work/)

---
![](https://raw.githubusercontent.com/xiekun1992/vsto_ppt/master/screenshots/1.png)
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/7.png?raw=true)

手动卸载插件，并删除`C:\Users\%用户名%\AppData\Local\Apps\2.0\`文件夹下所有内容，该文件夹为插件安装后所在的位置，卸载后可尝试命令行执行`rundll32 dfshim CleanOnlineAppCache`清除缓存，有时候只执行`rundll32 dfshim CleanOnlineAppCache`也有效，[参考](https://stackoverflow.com/questions/25980972/vsto-unable-to-install-this-application-because-an-application-with-the-same-id)

---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/3.png?raw=true)

从控制面板里面卸载掉插件即可，或者删除掉注册表中`HKEY_CURRENT_USER\Software\Microsoft\VSTA\Solutions\`,`HKEY_CURRENT_USER\Software\Microsoft\VSTO\Security\Inclusion\`,`HKEY_CURRENT_USER\Software\Microsoft\VSTO\SolutionMetadata\`下的带有插件名的项和`HKEY_CURRENT_USER\Software\Microsoft\VSTO\SolutionMetadata\`项中带有插件名的值

---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/4.png?raw=true)

如果安装的时候是从vmware的共享文件夹安装，会有这个提示，解决方式是把插件内容拷贝进虚拟机安装即可

---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/8.png?raw=true)

原因是指定位置的插件文件被删除了，此时插件在ppt中处于非活动状态，重新安装插件即可

---

`ThisAddIn.Timer_Elapsed(): System.InvalidCastException: 无法将类型为“System.__ComObject”的 COM 对象强制转换为接口类型“Microsoft.Office.Interop.PowerPoint._Application”。此操作失败的原因是对 IID 为“{91493442-5A91-11CF-8700-00AA0060263B}”的接口的 COM 组件调用 QueryInterface 因以下错误而失败: 类型不匹配。 (异常来自 HRESULT:0x8002802A (TYPE_E_WRONGTYPEKIND))。
   在 System.StubHelpers.StubHelpers.GetCOMIPFromRCW(Object objSrc, IntPtr pCPCMD, IntPtr& ppTarget, Boolean& pfNeedsRelease)
   在 Microsoft.Office.Interop.PowerPoint._Application.get_WindowState()
   在 UScienceAddIn.ThisAddIn.Timer_Elapsed(Object sender, ElapsedEventArgs e)`

本人遇到该情况在64位win10教育版上出现，电脑上装有`Office PowerPoint 2013(15.0.4420.1017) MSO (15.0.4420.1017) 32位`还有`wps2019`，这个情况应该是和环境中组件的版本有关的，尝试过重新安装当前Office依然不成功，准备同样的操作系统和Office、wps版本环境也没有复现，最后尝试安装`64位Office 2013(15.0.4420.1017) MSO (15.0.4420.1017)`解决的

---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/11.png?raw=true)

可能是vsto运行时版本低导致的，安装高版本的vsto运行时；或者卸载vsto运行时并重新安装

---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/14.png?raw=true)

没有使用VSTOInstaller安装插件，而是通过添加插件注册表项`vstolocal`来关联插件。手动删除插件的安装文件再启动ppt会出现这个问题；如果使用VSTOInstaller安装插件则不会

---
其他资料：[雨课堂帮助中心](https://www.yuketang.cn/help?detail=3)，[iSlide 帮助中心](https://support.islide.cc/hc/zh-cn/categories/360001448434-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)