# Results and Metrics

## 当前公开 re-release 结果

协议：`gdkvm-rerelease-v1`

完整 test cache：
- 100 view-samples
- 50 patients
- 200 ED/ES atomic cases

当前 README 报告：

| Metric | Result |
| --- | ---: |
| Dice | 0.9367208311 |
| IoU | 0.8827891934 |
| HD95 | 3.7239407633 mm |
| ASD | 1.4222699904 mm |
| Patient-bootstrap Dice 95% CI | [0.9305751160, 0.9426554169] |

## 非常重要的解释边界

这些是**新 re-release 结果**，不是 ICCV 2025 原论文数值。

不要把：
- 原论文结果；
- private remediation 中间结果；
- 当前 public re-release 结果

混成同一条 lineage。

## Metric authority

正式 metric 定义：
[evaluation/PROTOCOL.md](https://github.com/mykcs/gdkvm-rerelease-public/blob/main/evaluation/PROTOCOL.md)

机器可读 reference receipts：
[repro/receipts/](https://github.com/mykcs/gdkvm-rerelease-public/tree/main/repro/receipts)

## Clinical readout caveat

可选 clinical readout 使用 `single-view-area-length-v1`。

它是 **single-view surrogate**，不是 biplane Simpson。不要把两者等价描述。
