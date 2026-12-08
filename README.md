# Winter Letter Studio

Winter Letter Studio 是一个可以直接在浏览器打开的冬日来信 Demo：编辑贺卡、定制圣诞树、预览赠送版，并导出可保存的文件。

## 在线预览

**[点击打开 GitHub Pages 在线 Demo](https://zonezs.github.io/winter-letter-studio/)**

也可以直接体验独立圣诞树页面：[打开 tree.html](https://zonezs.github.io/winter-letter-studio/tree.html)

[![粉金光点动态预览](docs/demo-pink-gold.gif)](https://zonezs.github.io/winter-letter-studio/)

## 文件

- `index.html`：完整编辑器，包含贺卡、圣诞树、照片和导出流程。
- `tree.html`：独立圣诞树体验页。
- `LICENSE`、`THIRD_PARTY_NOTICES.txt`：许可与第三方声明。

## 联系方式

- 功能反馈、Bug 和定制需求：前往 [GitHub Issues](https://github.com/zonezs/winter-letter-studio/issues)
- 项目主页：[Winter Letter Studio](https://github.com/zonezs/winter-letter-studio)

### AI Studio 联系方式

扫码添加 AI Studio：

<img src="docs/contact-ai-studio.jpg" alt="AI Studio 联系二维码" width="320">

添加好友时请备注来意，例如：`Winter Letter Studio 定制`、`合作咨询`或`功能反馈`，方便及时处理。

提交定制需求时，请写明目标设备、希望修改的文字或视觉、是否需要独立页面，以及期望的交付时间。请不要在 Issue 中上传真实姓名、联系方式、私人照片或其他敏感信息。

## 如何定制

### 使用者定制

1. 打开在线 Demo，点击“编辑来信”。
2. 在“贺卡”中修改信件名称、收件人、标题、正文、落款和日期。
3. 在“场景”中选择“粉金光点”或“银蓝落雪”，继续调整树形、光带、树顶、粒子和音乐。
4. 在“照片”中添加最多 6 张照片并填写照片说明。照片默认只保存在当前浏览器或导出的文件中。
5. 点击“预览赠送”查看效果，再通过“保存”导出赠送版 HTML、可编辑副本、图片或树的样式。

### 产品级定制

可以定制品牌名称、Logo、页面文案、贺卡封面、GPT 生成图片、粉金或银蓝配色、背景音乐、圣诞树粒子效果、导出文件标题、移动端布局和独立域名。

当前仓库是无需后端的自包含静态 Demo；如果需要替换品牌素材或制作专属版本，请通过 GitHub Issues 提交需求，并附上目标平台、素材尺寸和希望保留的功能。

## 本地预览

在仓库目录运行：

```sh
python3 -m http.server 8080
```

然后打开 <http://127.0.0.1:8080/>。

这是纯静态 Demo，不需要账号、后端或外部 API。信件内容和照片默认只保存在当前浏览器或导出的文件中。

## 隐私说明

本仓库只发布脱敏后的静态 Demo，不包含个人照片、账号凭据、API Key、私人路径或个人联系方式。

## 许可

请同时阅读 `LICENSE` 与 `THIRD_PARTY_NOTICES.txt`。
