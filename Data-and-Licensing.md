# Data and Licensing

## Dataset

### CAMUS
从 CREATIS / Human Heart Project 获取。

### EchoNet-Dynamic
每位用户按 Stanford 当前 Research Use Agreement 自行获取。

仓库不重新分发受限 dataset bytes。

数据源与准备说明：
[data/SOURCES.md](https://github.com/mykcs/gdkvm-rerelease-public/blob/main/data/SOURCES.md)

## Derived caches

Derived caches 可以按仓库 pipeline 重建，但“可重建”不代表原始 dataset 可以重新分发。

## Source-code license

源代码：Apache License 2.0。

## Checkpoint publication policy

CAMUS-trained checkpoint 使用单独的保守 publication policy：
CC BY-NC-SA 4.0 / non-commercial scientific research，并要求 CAMUS attribution。

这是项目为了避免授予超过上游数据条款的权利而采用的保守政策，**不是**关于 model-weight derivative status 的法律判定。

## 一条实用规则

Code license、checkpoint policy、dataset terms 是三件不同的事。
不要因为源码是 Apache-2.0，就推断 dataset 或 checkpoint 自动拥有相同许可。
