![](https://raw.githubusercontent.com/xiekun1992/vsto_ppt/master/screenshots/1.png)


手动卸载插件，并删除`C:\Users\%用户名%\AppData\Local\Apps\2.0\`文件夹下所有内容，该文件夹为插件安装后所在的位置，卸载后可尝试命令行执行`rundll32 dfshim CleanOnlineAppCache`清除缓存，有时候只执行`rundll32 dfshim CleanOnlineAppCache`也有效


vsto 部署清单签名的证书或其位置不受信任
---
如果安装的时候是从vmware的共享文件夹安装，会有这个提示，解决方式是把插件内容拷贝进虚拟机安装即可



---


ThisAddIn.Timer_Elapsed(): System.InvalidCastException: 无法将类型为“System.__ComObject”的 COM 对象强制转换为接口类型“Microsoft.Office.Interop.PowerPoint._Application”。此操作失败的原因是对 IID 为“{91493442-5A91-11CF-8700-00AA0060263B}”的接口的 COM 组件调用 QueryInterface 因以下错误而失败: 类型不匹配。 (异常来自 HRESULT:0x8002802A (TYPE_E_WRONGTYPEKIND))。
   在 System.StubHelpers.StubHelpers.GetCOMIPFromRCW(Object objSrc, IntPtr pCPCMD, IntPtr& ppTarget, Boolean& pfNeedsRelease)
   在 Microsoft.Office.Interop.PowerPoint._Application.get_WindowState()
   在 UScienceAddIn.ThisAddIn.Timer_Elapsed(Object sender, ElapsedEventArgs e)

和环境有关（可能是因为同时安装了wps），与Office2013的版本无关，已知没有问题的：2013(15.0.4945.1000) 64位、2013(15.0.4420.1017) 64位、