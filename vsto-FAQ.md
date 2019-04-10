![](https://raw.githubusercontent.com/xiekun1992/vsto_ppt/master/screenshots/1.png)
---
删除文件夹下所有内容 `C:\Users\Administrator.DESKTOP-6TMD7UR\AppData\Local\Apps\2.0\`
---
`rundll32 dfshim CleanOnlineAppCache`


ThisAddIn.Timer_Elapsed(): System.InvalidCastException: 无法将类型为“System.__ComObject”的 COM 对象强制转换为接口类型“Microsoft.Office.Interop.PowerPoint._Application”。此操作失败的原因是对 IID 为“{91493442-5A91-11CF-8700-00AA0060263B}”的接口的 COM 组件调用 QueryInterface 因以下错误而失败: 类型不匹配。 (异常来自 HRESULT:0x8002802A (TYPE_E_WRONGTYPEKIND))。
   在 System.StubHelpers.StubHelpers.GetCOMIPFromRCW(Object objSrc, IntPtr pCPCMD, IntPtr& ppTarget, Boolean& pfNeedsRelease)
   在 Microsoft.Office.Interop.PowerPoint._Application.get_WindowState()
   在 UScienceAddIn.ThisAddIn.Timer_Elapsed(Object sender, ElapsedEventArgs e)