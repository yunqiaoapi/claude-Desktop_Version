# claude-Desktop_Version
Claude code 桌面版，怎么安装？小白看过来,不需要命令行操作，简单上手。

<img width="1080" height="848" alt="de522c90-4af3-4153-b780-ad3c0270b880" src="https://github.com/user-attachments/assets/518a8dcb-6f38-4318-89b2-8227cb8e725f" />

# 声明：
claude桌面版，必须要有魔法，因为claude限制很多地区的ip。建议用美国的。

1.登上魔法。

2.在window ping 两个地址：

<font style="color:rgb(51, 51, 51);background-color:rgb(237, 238, 240);">desktop.claude.ai</font>

<font style="color:rgb(51, 51, 51);background-color:rgb(237, 238, 240);">api.anthropic.com</font>

能ping通，再去下载桌面版。



3.点击[https://api.anthropic.com/api/desktop/win32/x64/msix/latest/redirect](https://api.anthropic.com/api/desktop/win32/x64/msix/latest/redirect)

去下载，安装。



# 配置：

**01****开启开发者模式**

1. 打开 Claude 桌面版，点击顶部菜单栏的 **Help**
2. 在菜单列表中找到并点击 **Troubleshooting**

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67472675/1778076295137-04cb0781-a125-4de1-8c6b-c21da8b20125.png)

3. 在弹出的子菜单中选择 **Enable Developer Mode**
4. <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67472675/1778076342506-51b05fe5-dea5-45c3-9986-25878bcb0937.png)
5. 在弹出的警告提示框中点击 **Enable** 确认开启



**02****配置第三方 API 参数**

1. 开启开发者模式后，点击顶部菜单栏新增的 **Developer** 选项
2. 选择 **Configure Third-Party Inference...** 进入配置页面
3. **连接类型**选择：Gateway (Anthropic-compatible)
4. **Gateway base URL** 填写：https://yunqiaoapi.com

```toml
https://yunqiaoapi.com
```

5. **Gateway API key** 填写：云桥平台获取的 API Key
   具体查看云桥的官方文档获取key。
7. **Gateway auth scheme** 选择：bearer
8. 配置完成后，点击页面底部的 **Apply locally**
9. 在弹出的提示框中点击 **Relaunch now** 重启应用

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67472675/1778076426835-bda60474-d004-46ae-b200-d59942dc7238.png)



**03****验证配置生效**

Claude 重启后，若配置成功，对话界面左下角将显示 Cowork 3P | Gateway，右下角模型信息将显示为智谱的 GLM-5.1。此时即可在输入框直接对话，调用智谱大模型进行交互。



<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/67472675/1778076592179-a45dbf87-8963-49ed-bb59-9b4bce3ead79.png)

----------------------------------------------------------------------------------



**<font style="color:rgb(51, 51, 51);">报错参考</font>**



<font style="color:rgb(51, 51, 51);">出现 “Virtual Machine Platform not available” 错误提示，是因为 Claude 桌面应用（Claude Desktop）或 Claude Code依赖 Windows 的底层虚拟化功能来运行其工作空间（通常基于 WSL2）。</font>

<font style="color:rgb(51, 51, 51);">请按照以下步骤依次操作，即可解决问题：</font>

### <font style="color:rgb(51, 51, 51);">第一步：启用 Windows 虚拟机平台功能</font>
<font style="color:rgb(51, 51, 51);">你可以通过图形界面或命令行两种方式启用该功能，推荐使用方法一（图形界面），更直观。</font>

#### <font style="color:rgb(51, 51, 51);">方法一：通过“Windows 功能”启用（推荐）</font>
1. <font style="color:rgb(51, 51, 51);">按下键盘上的</font><font style="color:rgb(51, 51, 51);"> </font>`Win + R`<font style="color:rgb(51, 51, 51);"> </font><font style="color:rgb(51, 51, 51);">键，打开运行窗口。</font>
2. <font style="color:rgb(51, 51, 51);">输入</font><font style="color:rgb(51, 51, 51);"> </font>`optionalfeatures.exe`<font style="color:rgb(51, 51, 51);"> </font><font style="color:rgb(51, 51, 51);">并回车，打开“Windows 功能”窗口。</font>
3. <font style="color:rgb(51, 51, 51);">在列表中找到并勾选以下选项：</font>
    - <font style="color:rgb(51, 51, 51);">✅</font><font style="color:rgb(51, 51, 51);"> ‌</font>**<font style="color:rgb(51, 51, 51);">Virtual Machine Platform</font>**<font style="color:rgb(51, 51, 51);">‌（虚拟机平台）</font>
    - <font style="color:rgb(51, 51, 51);">✅</font><font style="color:rgb(51, 51, 51);"> ‌</font>**<font style="color:rgb(51, 51, 51);">Windows Subsystem for Linux</font>**<font style="color:rgb(51, 51, 51);">‌（适用于 Linux 的 Windows 子系统，建议一并勾选）</font>
    - <font style="color:rgb(51, 51, 51);">✅</font><font style="color:rgb(51, 51, 51);"> ‌</font>**<font style="color:rgb(51, 51, 51);">Hyper-V</font>**<font style="color:rgb(51, 51, 51);">‌（如果列表中可见，也建议勾选；家庭版用户可能看不到此项，忽略即可）</font>
4. <font style="color:rgb(51, 51, 51);">点击“确定”，等待系统安装完成。</font>
5. <font style="color:rgb(51, 51, 51);">‌</font>**<font style="color:rgb(51, 51, 51);">必须重启电脑</font>**<font style="color:rgb(51, 51, 51);">‌才能生效。</font>

