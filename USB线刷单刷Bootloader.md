1. 下载安装"Kylin USB MP tool"，推荐从香蕉派官网下载W2的相应工具，[链接](https://download.banana-pi.dev/d/3ebbfa04265d4dddb81b/files/?p=%2FTools%2Fimage_download_tools%2Fw2_android_usb_download_tool.zip)
2. 安装"Kylin USB MP tool"之后，安装目录应该有个`Tempfile`文件夹
3. 将打包好的`bootloader.tar`放进`Tempfile`文件夹
4. 打开"Kylin USB MP tool"，选择**DDR type**，一般是`4DDR4_2GB`，然后点右边的**function**按钮，弹出的对话框勾选**only upgrade bootloader**，右边的日志框应该会出现类似`bootloader - ??? - length:`的文字，点**OK**
    
    提醒有线刷经验的机油，不用加载install.img固件
5. 板子进入USB线刷模式，并连接到电脑，连接成功"Kylin USB MP tool"应该会显示一个绿色安卓的图标，点击安卓图标即可刷机，进度100%后等几秒断开USB，板子拔电重启（如果板子有硬重置按钮可以直接按重置）
    
    刷机遇到问题请查阅"Kylin USB MP tool"安装目录下`doc`里面的文档，这里不赘述