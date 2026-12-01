# 雪夜来信 · A Winter Wish

在雪夜里拆开信封，听着音乐把圣诞树上的照片散成一片光。照片会轮流飞到镜头前，雪橇还会送来一封冬日来信。用创作版可以换成自己的照片和祝福，把整个雪景装进一个 HTML 文件送给朋友。

## 版本下载

| 版本 | 风格和功能 | 演示版 | 创作版 | 源码 |
| --- | --- | --- | --- | --- |
| 经典版 | 绿树、金色灯串与红色挂球 | [演示 HTML](./A_Winter_Wish_Letter_Song_Lite_Demo.html) | [创作 HTML](./A_Winter_Wish_Letter_Song_Lite.html) | [源码 ZIP](./A_Winter_Wish_Final_Source.zip) |
| 粉蓝调色版 | 可独立调两种颜色，飞散光点带柔和光晕，信纸可替换成自选照片 | [演示 HTML](./versions/powder-blue/A_Winter_Wish_Letter_Song_Lite_Demo.html) | [创作 HTML](./versions/powder-blue/A_Winter_Wish_Letter_Song_Lite.html) | [源码 ZIP](./versions/powder-blue/A_Winter_Wish_Final_Source.zip) |

点击想体验的 HTML 链接，在 GitHub 文件页选择右上方的 **下载原始文件（Download raw file）**，再用浏览器打开下载的文件。两个版本都可以离线使用。

<p align="center"><img src="./screenshots/demo-desktop.jpg" width="48%" alt="经典版的绿树、金色灯串和红色挂球"> <img src="./screenshots/powder-blue/night.jpg" width="48%" alt="粉蓝调色版默认的深色雪夜、粉蓝树枝和点状光珠"></p>

### 粉蓝调色版的信纸和飞散效果

擦开积雪时，完整的长方形照片保持原来的斜角和位置。文字写在照片中间的白色留空区。

<p align="center"><img src="./screenshots/powder-blue/letter.jpg" width="48%" alt="擦开积雪后露出的长方形圣诞照片和来信文字"> <img src="./screenshots/powder-blue/particles.jpg" width="48%" alt="散开后带柔和光晕的细小粉蓝光点和祝福卡"></p>

## 演示版 · 体验收件人看到的效果

1. 打开下载的演示版，点击火漆信封进入雪景并开启音乐。
2. 点树或点「散开回忆」，让内置的中文祝福卡轮流靠近镜头。横向拨动树时，挂在枝头的照片会扬起再摆回。电脑上可以滚轮缩放，鼠标移到画面上沿或下沿可以呼出工具栏。右上角的月亮图标可以切换白天、黄昏和夜晚。
3. 想读信时，点「雪橇来信」，跟着雪橇飞行，再擦开雪层。也可以点「直接读信」。

浏览器支持时，拆信会直接进入全屏。场景和创作面板右上角的全屏图标都能切换全屏，电脑上也可以按 `Esc` 退出。若预览窗口限制全屏，可以用 Edge 或 Chrome 直接打开本地 HTML。

<p align="center"><img src="./screenshots/demo-mobile.jpg" width="48%" alt="手机竖屏演示中靠近镜头的照片和漂浮灯光"> <img src="./screenshots/photo-blessing.jpg" width="48%" alt="手机相册里印着中文祝福的莓红卡片"></p>

## 创作版 · 做一份自己的来信

1. 打开下载的创作版并拆开信封。电脑上把鼠标移到画面顶部，再点 **ATELIER**。手机上可以直接点顶部的 **ATELIER**。
2. 选择最多 **24 张** JPG、PNG 或 WebP 照片，填写每张照片的相框文字，再编辑信件标题、收信人、正文和落款。粉蓝调色版还可以修改相册中显示的照片名称。
3. 粉蓝调色版默认呈现粉蓝夜景。在「雪景效果」里可以用三条滑杆分别替换原来的蓝色、替换原来的粉色，以及调节两种颜色的饱和度。两种颜色都可以各自选到黑色。「飞散光亮度」有柔和、默认、明亮和最亮四档。
4. 使用粉蓝调色版时，可以在「信纸背景」上传一张 JPG、PNG 或 WebP 照片。照片会加上浅色衬底，让文字易读。这个上传入口独立于树上的 24 张相册照片，点「恢复默认信纸」即可换回圣诞照片。
5. 点「导出分享 HTML」，把生成的 `A_Winter_Wish_Gift.html` 发给对方。照片、相框文字、信件和音乐都在这一个文件里。粉蓝调色版还会一并保存所选颜色、饱和度、飞散光亮度和信纸背景。对方下载后用浏览器打开，拆开信封就能看到你做好的效果。

照片在本机浏览器中处理。用同一个浏览器打开同一路径的创作版，可以继续本机草稿。想换设备或保存备份，可以点「下载草稿」，再在 ATELIER 里点「打开草稿」。手机上如果进入聊天附件预览，先下载 HTML，再用浏览器打开。

![ATELIER 工作室中的照片列表和信件编辑界面](./screenshots/creator-studio.jpg)

![粉蓝调色版创作面板的两条独立颜色滑杆、饱和度滑杆和飞散光亮度选项](./screenshots/powder-blue/controls.jpg)

## 源码

从版本表下载并解压对应的源码 ZIP，在源码目录中用 Node.js 22 或更新版本运行以下命令。

```bash
node scripts/pack.mjs
node scripts/verify.mjs
```

成品位于 `offline/` 目录。
