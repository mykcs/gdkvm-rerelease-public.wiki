# Reproduce

## 1. 安装

先读：
[docs/INSTALL.md](https://github.com/mykcs/gdkvm-rerelease-public/blob/main/docs/INSTALL.md)

## 2. 准备数据

数据入口：
[data/SOURCES.md](https://github.com/mykcs/gdkvm-rerelease-public/blob/main/data/SOURCES.md)

- CAMUS：从 CREATIS / Human Heart Project 获取。
- EchoNet-Dynamic：按 Stanford 当前 Research Use Agreement 获取。
- 仓库**不重新分发原始 dataset bytes**。

## 3. 获取并验证 checkpoint

当前 re-release checkpoint identity 以 README 为准。

验证命令：

```bash
python scripts/verify_checkpoint.py \
  --path gdkvm_rerelease_camus_v1_main_training_ckpt_3000.pth \
  --sha256 61b27142ab7ce88cd118e2f11f80c692c4f5696d1d57a399a6d8408fb82d7b57 \
  --bytes 421645549
```

不要只按文件名判断 checkpoint 是否正确。

## 4. 训练

```bash
python scripts/train_gdkvm.py \
  --config training/configs/camus-v1.yaml \
  --train-cache /authorized/camus-cache/train \
  --val-cache /authorized/camus-cache/val \
  --test-cache /authorized/camus-cache/test \
  --output /path/to/run
```

Formal mode 对 partial / wrong-split cache fail closed。

## 5. 评估

```bash
python scripts/evaluate_gdkvm_checkpoint.py \
  --config training/configs/camus-v1.yaml \
  --checkpoint gdkvm_rerelease_camus_v1_main_training_ckpt_3000.pth \
  --cache /authorized/camus-cache/test \
  --split test \
  --output checkpoint-eval.json
```

Metric protocol：
[evaluation/PROTOCOL.md](https://github.com/mykcs/gdkvm-rerelease-public/blob/main/evaluation/PROTOCOL.md)

## 6. Dataset-free smoke

```bash
python scripts/runtime_probe.py --profile eager-reference
python scripts/benchmark_gdkvm_runtime.py \
  --device cpu --modes eager --size 64 --frames 2 \
  --warmup 1 --iterations 2 \
  --output /tmp/gdkvm-runtime.json
```

Smoke 证明 runtime path 能工作，不等于正式 CAMUS 结果复现。
