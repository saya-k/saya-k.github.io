<h1 align="center">Holiday WebAR</h1>

<p align="center">
  <strong>节日互动贺卡 · 扫码看短片，识图拆贺卡</strong><br>
  Send a 10-second holiday greeting or unlock a personalized postcard with your camera.
</p>

<p align="center">
  <a href="https://saya-k.github.io/showcase/"><strong>浏览全部演示</strong></a> &nbsp; · &nbsp;
  <a href="https://saya-k.github.io/Christmas-1/">播放圣诞短片</a> &nbsp; · &nbsp;
  <a href="https://saya-k.github.io/Christmas/?pcTest=1">免相机预览</a> &nbsp; · &nbsp;
  <a href="https://github.com/saya-k/saya-k.github.io/issues">反馈问题</a>
</p>

<p align="center">
  <a href="./Christmas/targets/1.png"><img src="./Christmas/targets/1.png" alt="红帽雪人识别图" width="26%"></a>
  <a href="./Christmas/targets/2.png"><img src="./Christmas/targets/2.png" alt="驯鹿识别图" width="26.59%"></a>
  <a href="./Christmas/targets/3.png"><img src="./Christmas/targets/3.png" alt="姜饼人识别图" width="28.07%"></a>
  <br><sub>这三张图片可以直接用来体验 AR。点击任意一张放大，在另一台设备上打开贺卡并对准图片。</sub>
</p>

## 选一份节日祝福

**视频贺卡**打开即播放，约 10 秒，适合手机竖屏观看。初始静音，点左上角的扬声器打开声音。**WebAR 贺卡**会用相机识别指定图案，播放带昵称的节日问候，再让你亲手拆开信封。两种方式都不需要安装 App。

| 节日 | 视频贺卡 · 无需相机 | WebAR 贺卡 · 图像识别 |
| :--- | :--- | :--- |
| 圣诞节 · Christmas | [播放圣诞短片](https://saya-k.github.io/Christmas-1/) | [打开圣诞贺卡](https://saya-k.github.io/Christmas/) |
| 万圣节 · Halloween | [播放万圣节短片](https://saya-k.github.io/Halloween-1/) | [打开万圣节贺卡](https://saya-k.github.io/Halloween/) |
| 复活节 · Easter | [播放复活节短片](https://saya-k.github.io/Easter-1/) | — |
| 美国独立日 · Fourth of July | [播放独立日短片](https://saya-k.github.io/july4-1/) | — |

## 第一次体验 WebAR

1. **准备图案。** 在电脑上点开上方的雪人、驯鹿或姜饼人。也可以用[黑帽雪人](./Christmas/targets/4.jpg)或[圣诞袜](./Christmas/targets/5.jpg)。
2. **用手机打开贺卡。** 选择上表中的圣诞或万圣节 WebAR，点 **Tap to start AR**，允许访问相机。按提示输入昵称，点 **Start scanning**。
3. **对准图案。** 让完整图案进入取景框，避开反光。识别后等信封出现，点一下拆开贺卡。

没有第二台设备？打开[圣诞预览](https://saya-k.github.io/Christmas/?pcTest=1)或[万圣节预览](https://saya-k.github.io/Halloween/?pcTest=1)，选择 **PC test mode**，按提示输入昵称并选择编号。预览会跳过真实相机识别。

## 项目结构

| 实现 | 目录 | 内容 |
| :--- | :--- | :--- |
| HTML5 Video | [Christmas-1](./Christmas-1/) · [Halloween-1](./Halloween-1/) · [Easter-1](./Easter-1/) · [july4-1](./july4-1/) | 竖屏视频、静音切换与点按播放 |
| 8th Wall · Lottie | [Christmas](./Christmas/8thwall-test/) · [Halloween](./Halloween/8thwall-test/) | 图像识别、语音问候、信封与贺卡动画 |
| GitHub Pages | [showcase](./showcase/) | 节日演示选择页 |

<details>
<summary><strong>Unity WebGL · 早期 WebAR 示例与测试入口</strong></summary>

| 示例 | 在线体验 | 项目目录 |
| :--- | :--- | :--- |
| TEDI 01 | [打开 001](https://saya-k.github.io/webar-001/) | [webar-001](./webar-001/) |
| TEDI 02 | [打开 002](https://saya-k.github.io/webar-002/) | [webar-002](./webar-002/) |
| 圣诞 03 | [打开 003](https://saya-k.github.io/webar-003/) | [webar-003](./webar-003/) |
| 圣诞 04 | [打开 004](https://saya-k.github.io/webar-004/) | [webar-004](./webar-004/) |
| TEDI 测试 | [打开测试页](https://saya-k.github.io/webar-test/) | [webar-test](./webar-test/) |

</details>

## 本地预览与发布

在仓库根目录运行以下命令，无需构建前端：

```sh
python -m http.server 8000 --bind 127.0.0.1
```

打开 [localhost:8000/showcase/](http://localhost:8000/showcase/) 浏览示例。AR 引擎需要联网；手机相机体验请使用上方的 HTTPS 正式链接。

> **维护提示**：GitHub Pages 从 `main` 根目录发布。已印刷的二维码依赖原有路径，目录名、大小写和 `-1` 后缀都要保留。例如 `/Christmas/` 是 AR 贺卡，`/Christmas-1/` 是视频。新增节日请使用新目录，并同步更新演示页和上表。
