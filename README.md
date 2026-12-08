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
