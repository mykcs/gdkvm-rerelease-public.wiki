# GDKVM Re-release Wiki

> **这是一份公开阅读 / 复现导航。**
> 代码、协议、checkpoint identity、机器可读 receipt 和正式结果仍以主仓库为准。

GDKVM 是 **Echocardiography Video Segmentation via Spatiotemporal Key-Value Memory with Gated Delta Rule** 的公开 re-release。

原论文：
[ICCV 2025 paper](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_GDKVM_Echocardiography_Video_Segmentation_via_Spatiotemporal_Key-Value_Memory_with_Gated_ICCV_2025_paper.html)

## 这次 re-release 是什么

它是一次**现代化重写 + 重新训练 + 重新评估**，目标是让：
- implementation 更清楚；
- data contract 更明确；
- training / evaluation 可复现；
- metric semantics 可审计。

它**不是** 2025 原仓库 / 原环境的 byte-for-byte reconstruction。

## 快速导航

- [[Reproduce]]
- [[Results and Metrics]]
- [[Data and Licensing]]
- [[FAQ]]

主仓库：
https://github.com/mykcs/gdkvm-rerelease-public
