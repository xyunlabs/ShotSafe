<p align="center"><img src="docs/icon.svg" width="60" alt=""></p>
<h1 align="center">ShotSafe</h1>
<p align="center">分享截图前，先把私密信息遮好。图片只在你的浏览器里处理。</p>
<p align="center"><strong><a href="https://xyunlabs.github.io/ShotSafe/">在线使用</a></strong> · <a href="README.md">English</a> · <a href="CHANGELOG.md">更新记录</a></p>

| 原图 | 开启安全遮挡后 |
| :--- | :--- |
| ![示例联系人，邮箱和电话均为虚构数据](docs/before.png) | ![导出的图片中，邮箱和电话已被黑色实心色块覆盖](docs/after.png) |

## 用示例图试一次

1. [打开 ShotSafe](https://xyunlabs.github.io/ShotSafe/)，点击 **用示例图试一试**。也可以选择、拖入或粘贴 PNG、JPEG、WebP 图片。
2. 保持 **安全遮挡模式** 开启。拖动框住邮箱，再框住电话号码。四周多留一点余量，没盖全可以撤销重画。
3. 点击 **检查并导出**，确认重复出现的号码、二维码等都已遮好，再点击 **下载 PNG**。分享前打开下载的图片复查一遍。

![实际编辑界面，示例图的邮箱和电话已遮挡](docs/editor.png)

## 遮挡方式怎么选

每次打开新图片，默认启用安全遮挡模式。导出 PNG 时，框选区域会被不透明的黑色像素覆盖。编辑期间仍可撤销，直到清除图片或刷新页面。

关闭安全模式后可使用模糊和马赛克，文字仍有可能被辨认。重新开启安全模式会将已有遮挡和重做记录全部转为黑色。再次关闭也不会恢复之前的效果。

**哪些位置需要遮挡，由你自己判断。** 导出前的提醒无法自动发现漏掉的号码、反光中的文字或通知栏信息。

## 隐私与离线使用

- ShotSafe 在浏览器内处理图片，无需注册，不上传图片，也没有统计脚本。浏览器只保存语言偏好。托管平台 [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) 会出于安全目的记录访客 IP。
- **移除遮挡** 会重新显示原图。**清除图片** 会从编辑器中移除图片和编辑记录，不影响设备上的原文件、剪贴板或下载文件。
- 离线使用时，将 [网页原文件](https://raw.githubusercontent.com/xyunlabs/ShotSafe/main/index.html) 另存为 `index.html`，用现代浏览器打开即可。[所有代码](index.html) 都在这一个文件里，无需安装依赖或搭建服务器。
- 图片总像素上限为 1600 万，任意一边不得超过 8192 像素。导出保留原图像素尺寸，超长截图建议先分段。

## 后续计划

正在考虑长截图缩放和平移、调整遮挡区域大小、在设备上识别文字。v1.1.1 尚未提供这些功能。

[反馈问题](https://github.com/xyunlabs/ShotSafe/issues) 时，请附上浏览器、设备和复现步骤。配图请用内置示例或虚构数据。

[MIT 许可证](LICENSE) · [Xyun Labs](https://github.com/xyunlabs)
