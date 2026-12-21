# 《人工智能安全》配套实验镜像

> 《人工智能安全》(ISBN 978-7-121-53424-9) 配套实验镜像 | Lab env for AI Security.

本镜像为《人工智能安全》（陈恺研究员 著）配套实验书提供预配置的运行环境与实验代码，涵盖第 1 至第 7 章共 15 个实验（第 8、9 章不设配套实验）。

## 快速开始

在宿主机终端拉取镜像，查看可用实验编号。

```bash
docker pull creling/ai-security-labs:slim-cu132-v2
docker run --rm creling/ai-security-labs:slim-cu132-v2 lab --list
```

**有 NVIDIA GPU**　请先确保宿主机已安装兼容的 NVIDIA 驱动，并通过 NVIDIA Container Toolkit 为 Docker 启用 GPU。运行第 5 章的小规模示例，验证模型查询与蒸馏训练。成功时会显示 `CH5.1 SMOKE PASS`。

```bash
docker run --rm --gpus all creling/ai-security-labs:slim-cu132-v2 lab CH5.1 --smoke
```

**仅有 CPU**　可以运行第 6 章的主动遗忘实验，比较梯度回退和 Hessian 近似方法。成功时会显示 `CH6.2.1 CPU smoke PASS`。

```bash
docker run --rm creling/ai-security-labs:slim-cu132-v2 lab CH6.2.1 --smoke
```

## 按章节查找实验

| 章节 | 实验编号与内容 |
|---|---|
| 第 1 章 | **CH1.1** 对抗样本攻击（FGSM、PGD、迁移攻击）<br>**CH1.5** 对抗样本检测与对抗训练 |
| 第 2 章 | **CH2.1** 神经网络后门攻击<br>**CH2.2** 剪枝微调防御<br>**CH2.3** Neural Cleanse 后门检测 |
| 第 3 章 | **CH3.2** 模型白盒水印 |
| 第 4 章 | **CH4.1** 黑盒成员推理攻击<br>**CH4.2** 属性推理攻击与量化防御 |
| 第 5 章 | **CH5.1** 模型窃取攻击<br>**CH5.2** 输出净化与 PRADA 检测 |
| 第 6 章 | **CH6.2** 黑盒水印与剪枝鲁棒性<br>**CH6.2.1** 更新模型参数的主动遗忘方法 |
| 第 7 章 | **CH7.1** 联邦学习后门攻击与防御<br>**CH7.1.1** SISA 分片训练与机器遗忘<br>**CH7.2** 梯度泄露攻击（DLG）与防御 |

## 跟随实验书操作

在宿主机创建一个可重复进入的 GPU 容器。

```bash
docker run -it --name ai-security-labs --gpus all creling/ai-security-labs:slim-cu132-v2 bash
```

在容器内，使用 `lab` 从任意目录调用实验。以 CH5.1 为例，先查看实验说明，再按说明选择完整运行参数。

```bash
cd /opt/projects/CH5/CH5.1
cat README.md
lab CH5.1 --smoke
```

- **实验目录**　每个实验位于 `/opt/projects/章号/实验编号`，例如 `/opt/projects/CH7/CH7.1.1`。依赖已安装，请直接使用 `lab` 或项目中的 `bash run.sh`。
- **数据准备**　首次运行请按对应 README 联网下载，或将已有数据挂载到指定目录。
- **保留进度**　退出后可在宿主机执行 `docker start -ai ai-security-labs` 继续使用原容器。删除容器前请将训练结果复制到宿主机。使用 `--rm` 的临时容器退出后会自动删除。
