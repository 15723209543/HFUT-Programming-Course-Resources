# GitHub Pages 部署目录

本目录是原项目的独立静态网站部署版本。原项目其他文件和目录均保留在仓库根目录，未被本目录覆盖。

## GitHub Pages 设置

1. 将整个项目上传到 GitHub 仓库，保留 `bushu_web` 文件夹。
2. 打开仓库 `Settings` → `Pages`。
3. Source 选择 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/bushu_web`，点击 Save。
5. 等待 Actions 中 `pages build and deployment` 成功。

## 访问地址

`https://<GitHub用户名>.github.io/<仓库名>/`

## 重要说明

- GitHub Pages 发布的是 `bushu_web` 目录，不是仓库根目录。
- 原项目内容保留在仓库根目录，方便继续本地使用和维护。
- 请在公开仓库前审查 `bushu_web` 中网页正文是否含有不宜公开的个人资料或第三方受版权保护的内容。
