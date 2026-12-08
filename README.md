# Winter Letter Studio

Winter Letter Studio 是一个无需后端、打开即玩的圣诞树独立版 Demo。当前公开版本已移除原贺卡页面，专注于 4 款可编辑、可保存、适配移动端的圣诞树场景。

## 在线预览

| 版本 | 预览 |
| --- | --- |
| 粉金光点 | [打开 GitHub Pages](https://zonezs.github.io/winter-letter-studio/) |
| 月光冰蓝 | [打开独立版](https://zonezs.github.io/winter-letter-studio/tree-ice-blue.html) |
| 雪松香槟 | [打开独立版](https://zonezs.github.io/winter-letter-studio/tree-evergreen.html) |
| 莓果红金 | [打开独立版](https://zonezs.github.io/winter-letter-studio/tree-berry.html) |

[![粉金光点动态预览](docs/demo-tree-rose-gold.gif)](https://zonezs.github.io/winter-letter-studio/)

每个版本都支持拖动旋转、暂停动画、移动端编辑、保存 PNG、导出可编辑 HTML，以及保存和导入场景样式 JSON。

## 文件

- `index.html`：粉金光点版。
- `tree-ice-blue.html`：月光冰蓝版。
- `tree-evergreen.html`：雪松香槟版。
- `tree-berry.html`：莓果红金版。
- `LICENSE`、`THIRD_PARTY_NOTICES.txt`：许可与第三方声明。

## 联系方式

- 功能反馈、Bug 和定制需求：前往 [GitHub Issues](https://github.com/zonezs/winter-letter-studio/issues)
- 项目主页：[Winter Letter Studio](https://github.com/zonezs/winter-letter-studio)

### AI Studio 联系方式

扫码添加 AI Studio：

<img src="docs/contact-ai-studio.jpg" alt="AI Studio 联系二维码" width="320">

添加好友时请备注来意，例如：`Winter Letter Studio 定制`、`合作咨询` 或 `功能反馈`，方便及时处理。

提交定制需求时，请写明目标设备、希望修改的文字或视觉、是否需要独立页面，以及期望的交付时间。请不要在 Issue 中上传真实姓名、联系方式、私人照片或其他敏感信息。

## 如何定制

### 使用者定制

1. 先从 README 上方选择一个配色版本。
2. 点击“编辑”，调整树形、光带、树顶、粒子、背景和镜头参数。
3. 点击“保存”，导出 PNG、可编辑 HTML 或场景样式 JSON。
4. 导出的 HTML 可以离线打开，也可以作为独立页面继续修改。

### 产品级定制

可以定制产品名称、Logo、页面文案、4 套主题配色、粒子效果、导出文件标题、移动端布局和独立域名。

当前仓库是自包含静态 Demo，不需要账号、后端或外部 API。如需替换品牌素材或制作专属版本，请通过 GitHub Issues 提交需求，并附上目标平台、素材尺寸和希望保留的功能。

## 本地预览

在仓库目录运行：

```sh
python3 -m http.server 8080
```

然后打开 <http://127.0.0.1:8080/>。

也可以直接访问：

```text
http://127.0.0.1:8080/tree-ice-blue.html
http://127.0.0.1:8080/tree-evergreen.html
http://127.0.0.1:8080/tree-berry.html
```

## 隐私说明

本仓库只发布脱敏后的静态 Demo，不包含个人照片、账号凭据、API Key、私人路径或个人联系方式。二维码仅用于用户主动联系 AI Studio，README 不公开邮箱或手机号。

## 许可

请同时阅读 `LICENSE` 与 `THIRD_PARTY_NOTICES.txt`。
