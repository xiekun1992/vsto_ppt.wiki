ppt启动后直接进入放映模式
---
`C:\Program Files\Microsoft Office\Office15\POWERPNT.EXE /S 目标ppt`，更多信息见[ppt启动参数](https://support.office.com/en-us/article/command-line-switches-for-microsoft-office-products-079164cd-4ef5-4178-b235-441737deb3a6?ocmsassetID=HA010153889&CTT=1&CorrelationId=64ef14ba-f45c-4789-9cd1-b939b255a4ae&ui=en-US&rs=en-US&ad=US#ID0EAABAAA=PowerPoint,_PowerPoint_Viewer)

vsto插件中获取集合元素下标都是从1开始，从0开始会报错
---

vsto ppt插入与原始文件一样大小的图片
---
默认直接插入图片ppt会对图片进行放大，使用以下方式保持图片尺寸：

`msPowerPoint.Shape pic;`  
`pic = Sld.Shapes.AddPicture(coverUrl, msOffice.MsoTriState.msoFalse, msOffice.MsoTriState.msoTrue, 0, 0);`  
`pic.ScaleHeight(1f, msOffice.MsoTriState.msoTrue);`  
`pic.ScaleWidth(1f, msOffice.MsoTriState.msoTrue);`

PPT链接外部时有安全提示框
---
![](https://github.com/xiekun1992/vsto_ppt/blob/master/screenshots/5.png?raw=true)

ppt超链接指向.bat，.exe之类的文件都会有这种提示，但是类似.txt的不会

[解决办法](https://support.microsoft.com/en-us/help/925757/how-to-enable-or-disable-hyperlink-warning-messages-in-2007-office-pro)