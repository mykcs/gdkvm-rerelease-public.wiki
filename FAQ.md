# FAQ

## 这是原 ICCV 2025 仓库的原样复刻吗？
不是。它是现代化 rewrite / retrain / re-evaluation line，保留 GDKVM 科学 lineage，但不是 byte-for-byte reconstruction。

## README 里的 Dice 是论文原始结果吗？
不是。那是新的 `gdkvm-rerelease-v1` re-release 结果。

## 数据集在仓库里吗？
不在。CAMUS / EchoNet-Dynamic 都需要按各自上游规则获取。

## 可以只运行一个不需要 dataset 的 smoke 吗？
可以。见 [[Reproduce]] 的 Dataset-free smoke。它只证明 runtime path，不证明正式数据集结果。

## Reference runtime 是什么？
当前 v1 reference contract：single GPU、eager execution、contiguous memory layout、FP32。

`torch.compile(mode="default")` 是可选工程优化，不是科学 authority。

## 为什么 Wiki 不复制所有实验细节？
因为 Wiki 是公开导航层。正式 protocol、代码、receipt 和 checkpoint identity 要保持在版本化主仓库里，避免形成第二份会漂移的“结果真相”。
