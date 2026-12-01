# 模型文件

## lcnet100_h_e_bifpn_256_fp32.onnx

- **来源**：[DocAligner](https://github.com/DocsaidLab/DocAligner) v1.1.1
- **许可**：Apache-2.0
- **用途**：文档四角热力图检测。输入 `(1, 3, 256, 256)` 的 0..1 归一化 RGB，
  输出 `(1, 4, H, W)`：4 个通道分别对应左上 / 右上 / 右下 / 左下四角。
- **大小**：4.77 MB
- **SHA256**：`9e420af2bd6bd29d3546ff4ca3e7557edafe9b3ce240ad1f4896e0d652c15e26`
- **许可全文**：https://github.com/DocsaidLab/DocAligner/blob/main/LICENSE（Apache-2.0）
- **加载方式**：只在用户导入图片时由 Worker 按需下载，不会阻塞首屏。

本文件随项目一起发布，便于离线与自托管；如需更新，请从上述官方 Release 重新下载。
