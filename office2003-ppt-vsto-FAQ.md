使用Admin权限启动的程序打开Office2003时，插件加载提示`未加载。加载COM加载项时出现运行错误。`，通过创建系统环境变量`VSTO_SUPRESSDISPLAYALERTS`为0，可以看到报错信息，

![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/16.png?raw=true)

但有时可能无效，通过命令行执行`CasPol.exe -u -ag All_Code -url "E:\Program Files (x86)\Default Company Name\AddIn\*" FullTrust -n "<name>"`可以添加插件位置信任，但是不一定有效。[相关链接](https://docs.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2008/zdc263t0(v=vs.90))

可以通过以基本用户运行进程来解决：[相关链接](https://superuser.com/questions/171917/force-a-program-to-run-without-administrator-privileges-or-uac)
>C#: <br>
>ProcessStartInfo processInfo = new ProcessStartInfo(); <br>
>processInfo.UseShellExecute = true; <br>
>processInfo.CreateNoWindow = true; <br>
>processInfo.WindowStyle = ProcessWindowStyle.Hidden; <br>
>processInfo.Arguments = " /trustlevel:0x20000 \"C:\\Program Files (x86)\\Microsoft Office\\OFFICE11\\POWERPNT.EXE " + fileName + "\""; <br>
>processInfo.FileName = "runas.exe"; <br>
>Process.Start(processInfo); <br>

>cmd: <br>
>runas /trustlevel:0x20000 "program with arguments" <br>