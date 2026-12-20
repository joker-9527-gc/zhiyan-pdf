# 安全审查与加固记录（audited fork）

基线：上游 stanlll-cloud/zhiyan-pdf v1.0.1（commit 49c0b7f6c801fbbc29d8ea0efcea2ad8cda21485）。
本 fork 不自动同步上游；任何上游新代码都不会自动进入本仓库或已发布的 exe。

## 未来更新通道清单

| 通道 | 现状 | 处置 |
|---|---|---|
| 应用自动更新/版本检查/远程配置 | 源码无任何更新检查、遥测或远程配置代码 | 无需切断，本来就没有；exe 完全离线 |
| 运行时下载（OCR 模型/字体/插件/CDN） | 无：前端资源全部本地打包，OCR 用系统 Vision（macOS）或本机已装 Tesseract，不下载模型 | 无需切断；Windows 无 Tesseract 时 OCR 不可用，不会联网补下载 |
| pip 依赖 | 上游 requirements 全部 `>=` 未锁版、无哈希，构建时拉最新版 | 已切断：Windows 构建改用 requirements-windows-lock.txt，17 个包全部锁确切版本 + SHA256 哈希（--require-hashes）；requirements-desktop.txt 锁确切版本 |
| pip 自升级 | 构建脚本 `pip install --upgrade pip` 拉最新 pip | 已移除（Windows/macOS 构建脚本） |
| GitHub Actions 引用 | actions/checkout@v4 等按 tag 引用，tag 可被移动 | 未切断：当前 gh token 无 workflow scope，推送 workflow 修改被 GitHub 拒绝。待锁 SHA：checkout 11d5960a326750d5838078e36cf38b85af677262、setup-python a26af69be951a213d495a4c3e4e4022e16d87065、upload-artifact ea165f8d65b6e75b540449e92b4886f43607fa02、download-artifact d3f86a106a0bac45b974a628896c90dbdf5c8093、action-gh-release 3bb12739c298aeb8a4eeaf626c5b8d85266b0e65。用户可在 GitHub 网页编辑器手动替换，或给 token 加 workflow scope 后推送 |
| 构建工具链 | windows-latest/macos-latest runner 与 Python 3.12 补丁版浮动 | 残余风险：runner 镜像由 GitHub 维护，无法完全锁定；已发布 exe 不受影响，只影响未来重构建 |
| PyInstaller | 上游 `>=6.10.0` 未锁 | 已锁 6.22.3 + 哈希（见 lock 文件） |
| fork 上游同步 | GitHub fork 不自动同步 | 已确认：不点 Sync fork，上游更新进不来 |
| Release 资产替换 | 仓库写权限者可替换资产 | 防护：Release 附 SHA256SUMS.txt，下载后核对哈希；建议开启账号 2FA |

## 其他加固
- 本地服务器新增 Host/Origin 回环校验，防 DNS rebinding 从恶意网站访问本地 API。
- 移除 README 中的 affiliate 推广链接（应用内本无推广链接）。
- pymupdf 锁 1.28.2 而非最新 2.3：2.x 新增 onnxruntime/numpy 等一串重依赖，本应用用不到，缩小攻击面。

## 残余风险
- exe 未做代码签名，Windows SmartScreen 会拦截提示，需手动放行。
- 本地 API 无鉴权（绑 127.0.0.1 随机端口 + Host 校验）；本机其他程序理论上可访问。
- 上游仓库无 license 文件，再分发授权口径不明确。
