# 鲸渡

![白昼跃起，落日潜水，月下重返](preview.gif)

[八秒有声短片](demo.mp4) · [双语提示词](prompts.md)

鲸的一次换气过去了一天。等到灯塔扫过海面，看它会从哪里回来。

## 做三张同姿海报

下载仓库并解压，直接用新版浏览器打开 `index.html`。网页是静音动画，配乐与浪声在单独的短片里。

1. 勾选 **Hold pose**，按 **Day、Sunset、Moonrise** 切换光线，每次点 **Save still** 保存一张 1080 像素方图。取消锁定后，落日一幕会留出鲸潜入水下的空海面。
2. **Whale PNG · α** 保存 1080 × 760 的[透明鲸素材](example.png)，采用独立构图。解锁后可以拖动时间条挑选鳍与尾巴的姿势。
3. 打开 [Teruns 前后对比工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=hy_whale&utm_campaign=before-after-studio&utm_content=before-after-studio)，依次选[白天](before.png)和[月夜](after.png)，点 **Side by side**，在 **Adjust individual images** 下选 **Show whole image**。可以导出并排图或对比视频。原片的跃鲸、透明素材和配乐由本项目单独制作。

[腾讯混元 Hy Image 3.5 发布页](https://hy.tencent.com/research/hy-image35)和 [TokenHub 文档](https://cloud.tencent.com/document/product/1823/135745)介绍了组图与透明图能力。可用两份提示词分别尝试，留意眼睛位置和长鳍花纹是否延续。

本项目是 Teruns 独立创作。画面由 Canvas 绘制，声音为原创合成。本地无需密钥，未调用模型。提示词未经上游实跑，外部服务有各自的权限、费用和使用条款。本项目原创文件按 MIT 许可提供。
