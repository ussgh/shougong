# 手工活咨询

网站由 GitHub Pages 发布：

- 首页：https://ussgh.github.io/shougong/
- 二维码管理后台：https://ussgh.github.io/shougong/admin.html

## 更新二维码

1. 在 GitHub 为 `ussgh/shougong` 创建 Fine-grained Personal Access Token。
2. 只授予此仓库的 Contents：Read and write 权限。
3. 打开二维码管理后台，输入 Token 并验证。
4. 选择新二维码并保存。后台会将图片提交到 `consultation-code-v2.webp`；GitHub Pages 部署完成后，访客会看到新二维码。

Token 仅保存在当前浏览器的 session storage，不会写入仓库。完成操作后可在后台退出登录。

如果验证提示 Token 格式无效，请直接粘贴 GitHub 生成的 PAT；不要包含引号、说明文字、空格或中文字符。
