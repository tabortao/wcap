wcap
====

> [English](README.md)

简单高效的 Windows 屏幕录制工具。

从此处获取最新版本：[wcap-x64.exe][] 或 [wcap-arm64.exe][]

本项目是 [mmozeiko/wcap](https://github.com/mmozeiko/wcap) 的汉化版本；托盘菜单中的「关于」指向 https://github.com/tabortao/wcap 。

**注意**：Windows Defender 或其他杀毒软件可能会将其误报为病毒。

功能
====

 * 按 <kbd>Ctrl + PrintScreen</kbd> 开始录制当前显示器（鼠标指针所在的那块屏幕）
 * 按 <kbd>Ctrl + Win + PrintScreen</kbd> 开始录制当前活动窗口
 * 按 <kbd>Ctrl + Shift + PrintScreen</kbd> 选择并录制当前显示器上的固定区域
 * 再次按下上述任意组合键即可停止录制
 * 右键或双击托盘图标可修改设置
 * 视频使用 [H264/AVC][]、[H265/HEVC][] 或 [AV1][] 编码，HEVC 与 AV1 支持 10 位色深
 * 音频使用 [AAC][] 或 [FLAC][] 编码
 * 窗口捕获可录制整个窗口区域（含标题栏与边框），也可只录制客户区
 * 窗口捕获可录制**应用程序本地音频**，不包含其他系统或进程的音频
 * 可选择从捕获中排除鼠标指针、关闭录制指示边框，或保留/去除窗口圆角
 * 可按秒数或文件体积（MB）限制录制时长
 * 可限制最大宽度、高度或帧率——超出限制的帧会被自动缩小
 * 限制最大宽/高时，可进行**伽马校正缩放**
 * 可选**改进色彩转换**：调整输出的 YUV 值，使亮度更贴近原始 RGB 输入

细节
====

wcap 使用自 Windows 10 1903（2019 年 5 月更新，19H1）起提供的 [Windows.Graphics.Capture][wgc] API 来捕获窗口或整个显示器的内容。捕获到的纹理会提交给 Media Foundation，由硬件加速编码器编码成 mp4 文件。由于使用了合成器捕获与硬件加速编码，CPU 与内存占用都非常低。

你可以在设置中选择只捕获客户区，或捕获整个窗口大小——对于标准窗口样式，客户区不包含标题栏和边框。录制出的视频尺寸由窗口的初始大小决定。

硬件编码器默认开启，可以在设置中关闭。如果硬件视频编码无法正常工作，请确保显卡驱动已更新，此时视频会改用 [Microsoft Media Foundation H264][MSMFH264] 软件编码器。在较老的显卡上，建议显式使用软件编码器，因为它们自带的硬件编码质量不佳。

音频通过 [WASAPI loopback recording][] 捕获，并使用 [Microsoft Media Foundation AAC][MSMFAAC] 编码器编码；也可以是 Media Foundation 中未公开的 FLAC 编码器（它似乎在 Windows 10 和 11 上始终存在）。

可以在设置中将录制的 mp4 设为分片 mp4 格式（仅 H264 支持）。分片 mp4 不需要「收尾 finalize」，因此即使程序或显卡驱动崩溃、或磁盘空间耗尽，已写入的部分文件仍然可以播放。缺点是分片 mp4 会稍大一些，且拖动进度条会慢一些。

可以使用设置对话框限制视频分辨率——若最大宽度/高度设为非零值，捕获的图像会按比例缩小以保持宽高比。类似地，也可以降低捕获帧率来限制每秒帧数。设为 0 时使用合成器帧率，通常就是显示器刷新率。较低的视频帧率在相同码率下能提供更高画质，并降低 GPU 占用。如果录制时发现丢帧较多，可尝试降低分辨率和帧率。

只有在 Windows 10 2004（2020 年 5 月更新，20H1）或更高版本上，才能关闭鼠标指针捕获。

在 Windows 11 上，可以关闭黄色的录制边框，也可以关闭窗口圆角。在 Windows 11 24H2 上，窗口捕获模式还可以启用次级窗口捕获——当弹出窗口或工具窗口（如「打开文件」对话框）与主窗口相交时也能一起录进去。

软件 HEVC 编码
==============

在 CPU 上进行软件 HEVC 编码需要安装 Microsoft Store 中的 HEVC 视频扩展，并且只支持 8 位编码。无需打开商店应用，可按以下步骤直接获取安装包：

1) 打开 https://store.rg-adguard.net/
2) 在 `Retail` 渠道中搜索 `https://www.microsoft.com/store/productId/9n4wgh0z6vhq`
3) 下载并运行它给出的 .appxbundle 安装包

用 mp4 制作 gif
================

如果想把录制的 mp4 转成 gif，可以用下面的 .bat 脚本：

    ffmpeg.exe -hide_banner -nostdin -loglevel fatal -stats -y -i %1 -filter_complex "[0]fps=15,split[v0][v1];[v0]palettegen=stats_mode=full[p];[v1][p]paletteuse" %~n1.gif

如果想每帧都重新生成调色板，以获得更丰富的颜色（但文件更大）：

    ffmpeg.exe -hide_banner -nostdin -loglevel fatal -stats -y -i %1 -filter_complex "[0]fps=15,split[v0][v1];[v0]palettegen=stats_mode=single[p];[v1][p]paletteuse=new=1" %~n1.gif

把这一行放进 `make_gif.bat` 文件，将 [ffmpeg][] 可执行文件放在它旁边，然后把 .mp4 文件拖到批处理文件上即可。
把 `fps=15` 改成想要的帧率（或删掉以使用原始视频帧率）。关于 [paletteuse][] 的抖动参数，请查看它的文档。

编译
====

从源码编译需要安装 [Visual Studio][VS]，然后直接运行 `build.cmd`。构建产物会输出到 `build\` 目录（例如 `build\wcap-x64.exe`）。

许可证
======

本软件已发布到公有领域，不受任何限制。

任何人都可以出于任何目的（商业或非商业）、以任何方式，以源代码或编译后二进制的形式复制、修改、发布、使用、编译、出售或分发本软件。

[wcap-x64.exe]: https://raw.githubusercontent.com/wiki/mmozeiko/wcap/wcap-x64.exe
[wcap-arm64.exe]: https://raw.githubusercontent.com/wiki/mmozeiko/wcap/wcap-arm64.exe
[wgc]: https://blogs.windows.com/windowsdeveloper/2019/09/16/new-ways-to-do-screen-capture/
[MSMFH264]: https://docs.microsoft.com/en-us/windows/win32/medfound/h-264-video-encoder
[VS]: https://visualstudio.microsoft.com/vs/
[WASAPI loopback recording]: https://docs.microsoft.com/en-us/windows/win32/coreaudio/loopback-recording
[MSMFAAC]: https://docs.microsoft.com/en-us/windows/win32/medfound/aac-encoder
[ffmpeg]: https://ffmpeg.org/
[paletteuse]: https://ffmpeg.org/ffmpeg-filters.html#paletteuse
[H264/AVC]: https://en.wikipedia.org/wiki/Advanced_Video_Coding
[H265/HEVC]: https://en.wikipedia.org/wiki/High_Efficiency_Video_Coding
[AV1]: https://en.wikipedia.org/wiki/AV1
[AAC]: https://en.wikipedia.org/wiki/Advanced_Audio_Coding
[FLAC]: https://en.wikipedia.org/wiki/FLAC
