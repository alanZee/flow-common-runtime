# Flow Common Runtime SIF

This repository distributes Linux amd64 Apptainer SIF images for two CUDA runtime variants, with separate CPU CFD and CUDA AI Python environments. The CUDA 12.6 variant has an original v1 image and a bilingual v2 image. The images contain general runtime libraries, not project source code, datasets, trained weights, or credentials. Optional nvmath/cuDSS sparse-direct libraries are supplied separately by the user.

## CUDA 12.6 bilingual image (v2)

The [CUDA 12.6 bilingual Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v2-bilingual) provides one Linux amd64 Apptainer SIF in three parts. Download without signing in, verify each part, assemble in order, and verify the image:

```sh
curl -fL -o cu126-v2-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-00
curl -fL -o cu126-v2-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-01
curl -fL -o cu126-v2-part-02 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-02
printf '%s  %s\n' 1e5dba65dc628cd41a64fb262f7e2c55ccab659d028eb830b06c84fe6e86aac1 cu126-v2-part-00 d36ac71f42ed534c20e70d9e16bb4ac65f07955f3b627c2b290c5fa08c38acb7 cu126-v2-part-01 7c9c6de2aa9033f6fb10577d03135b7e58a0bdc9c126f341ee4dc284332ea154 cu126-v2-part-02 | sha256sum -c -
cat cu126-v2-part-00 cu126-v2-part-01 cu126-v2-part-02 > flow-common-cu126-v2.sif
printf '%s  %s\n' e0d2af8eebae2e7e131284698f0cb14b88392327c157c9298fd6be3ba5e77be8 flow-common-cu126-v2.sif | sha256sum -c -
```

The image contains English-first, Chinese-second `/PUBLIC_README.md` and `/THIRD_PARTY_NOTICES.md`; original third-party license texts remain unchanged. This release changes those two first-party documents and their `/opt/recipe/` copies, not the intended runtime stack. It contains PyTorch 2.11.0+cu126 and CUDA 12.6 dependencies. The image does not bundle project source, datasets, model weights, credentials, or optional cuDSS/nvmath libraries. Bind application source and data separately. A CUDA 12.6-compatible host driver is required. The exact v2 SIF also completed two fixed two-dimensional engineering feedback loops on an RTX 4060 Ti under Apptainer, with separately bound application source and CUDA 12 cuDSS/nvmath: CUDA policy to CPU Nek for two decisions (408 native steps), and same-process CUDA policy with PhiFlow Mesh for two full 0.025 s intervals (5,000 steps). Fresh untrained policies were used; the Release notes give the verification scope and scientific limits.

The earlier [CUDA 12.6 v1 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v1) remains available with its original image SHA-256 `9d848dea6e1124069eea043ff85806bedad4d28ed7c99b5c68914dbc4e54669a`. Its image-internal first-party documents are English only; it is retained for reproducibility.

## Earlier CUDA 12.6 v1 variant for compatible RTX 4060 hosts

The [original CUDA 12.6 v1 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v1) contains three parts of one SIF. Download without signing in, verify each part, then assemble and verify the image:

```sh
curl -fL -o cu126-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-00
curl -fL -o cu126-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-01
curl -fL -o cu126-part-02 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-02
printf '%s  %s\n' 903140e1c12de6d7ab50b4c1ce09fbf31e532b770d58c65368f48066591fe9fd cu126-part-00 6342ab5425c4ff54120d3b82891c6ba16dbcf5680ae5bb5389f405dc23a70c7d cu126-part-01 e8ce68e2f020165e2d4d822d1ddad30466ca9d0ef88f0971a5503ca9de605c7c cu126-part-02 | sha256sum -c -
cat cu126-part-00 cu126-part-01 cu126-part-02 > flow-common-cu126.sif
printf '%s  %s\n' 9d848dea6e1124069eea043ff85806bedad4d28ed7c99b5c68914dbc4e54669a flow-common-cu126.sif | sha256sum -c -
```

This variant uses PyTorch 2.11.0+cu126 and official CUDA 12.6 Python dependencies. The completed SIF passed its CPU role check and single-node two-rank MPI check; on a host with an NVIDIA 560.35.05 driver and RTX 4060 Ti, CUDA FP64 backward and the fixed two-frame, untrained LaPON consumer passed. With separately bound application source and CUDA 12 cuDSS/nvmath, an engineering run also completed two policy-feedback decisions with CPU Nek CFD (408 native steps) and, separately, two 0.025 s intervals of same-process GPU PhiFlow and GPU policy (5,000 steps). These runs used this exact v1 image. They show bounded interface operation, not CFD accuracy, trained-model capacity, or control efficacy.

## CUDA 13 variant

The separately retained [CUDA 13 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261203-sif-v1) has two parts. Download and verify it with its original identity:

```sh
curl -fL -o release-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-00
curl -fL -o release-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-01
printf '%s  %s\n' bd2d0da1da637e82406257bf0646d2aa9a0f7c0003cb2f2fad8c7986b4659450 release-part-00 9f6574f364b215231cb653f58b6bcb03006bd8609b683400c73a97fbc0c9fc1c release-part-01 | sha256sum -c -
cat release-part-00 release-part-01 > flow-common-cu13.sif
printf '%s  %s\n' 941b96dba4055d635f2dd3a3996ce168ef0b630c1c91c9c6c6e235337f0fc2b8 flow-common-cu13.sif | sha256sum -c -
```

The original parts are 1,677,721,600 and 1,677,213,696 bytes. On 2026-12-06, anonymous download of both, their individual hashes, the assembled SIF hash, and the CPU smoke check passed. The CUDA 13 candidate had also passed CPU import, single-node two-rank MPI, and CUDA/cuDSS smoke checks through the AI role launcher. Its host driver requirements differ from those of the CUDA 12.6 variant.

## Use and scope

For any assembled image, use `apptainer exec --cleanenv IMAGE /opt/cfd/bin/python /opt/recipe/smoke_cpu.py` for the CPU role. On a compatible GPU host, use `apptainer exec --cleanenv --nv --env CUDA_VISIBLE_DEVICES=0 IMAGE /opt/ai/bin/python /opt/recipe/check_ai_environment.py --require-cuda` on a one-GPU host for the AI role. Bind your own application source and data. The images do not promise custom CUDA extension compilation. Each SIF contains `/PUBLIC_README.md`, `/THIRD_PARTY_NOTICES.md`, component notices under `/licenses/`, and package license metadata. See [third-party notices](THIRD_PARTY_NOTICES.md). Runtime startup does not establish scientific accuracy or compatibility with a particular application. The GHCR tag has not been published; these public Releases are the download channel.
---

# 中文：Flow Common Runtime SIF

本仓库提供两种 CUDA 运行环境的 Linux amd64 Apptainer SIF，均包含 CPU CFD 与 CUDA AI 两套 Python 环境。CUDA 12.6 另有原始 v1 和双语 v2 两个镜像身份。镜像用于通用运行依赖，不内置项目源码、数据集、训练权重或凭据。可选的 nvmath/cuDSS 稀疏直接求解库须由使用者另行绑定。

## 中文：CUDA 12.6 双语镜像（v2）

[CUDA 12.6 双语版本](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v2-bilingual) 将一份 Linux amd64 Apptainer SIF 分成三段。无需登录即可下载，先分别校验，再按顺序拼合并校验整镜像：

```sh
curl -fL -o cu126-v2-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-00
curl -fL -o cu126-v2-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-01
curl -fL -o cu126-v2-part-02 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v2-bilingual/cu126-v2-part-02
printf '%s  %s\n' 1e5dba65dc628cd41a64fb262f7e2c55ccab659d028eb830b06c84fe6e86aac1 cu126-v2-part-00 d36ac71f42ed534c20e70d9e16bb4ac65f07955f3b627c2b290c5fa08c38acb7 cu126-v2-part-01 7c9c6de2aa9033f6fb10577d03135b7e58a0bdc9c126f341ee4dc284332ea154 cu126-v2-part-02 | sha256sum -c -
cat cu126-v2-part-00 cu126-v2-part-01 cu126-v2-part-02 > flow-common-cu126-v2.sif
printf '%s  %s\n' e0d2af8eebae2e7e131284698f0cb14b88392327c157c9298fd6be3ba5e77be8 flow-common-cu126-v2.sif | sha256sum -c -
```

镜像内的 `/PUBLIC_README.md` 和 `/THIRD_PARTY_NOTICES.md` 均为英文在前、中文在后；第三方原始许可文本保持不变。此版只改变这两份自有文档及其 `/opt/recipe/` 副本，不改变预期运行软件栈。镜像包含 PyTorch 2.11.0+cu126 和 CUDA 12.6 依赖，不内置项目源码、数据集、模型权重、凭据或可选的 cuDSS/nvmath 库。应用源码与数据须另行绑定。宿主驱动须兼容 CUDA 12.6。准确 v2 SIF 还在 Apptainer 与 RTX 4060 Ti 上直接完成两条固定二维工程反馈闭环，应用源码与 CUDA 12 cuDSS/nvmath 另行绑定：CUDA 策略驱动 CPU Nek 两次决策（408 个原生步），同进程 CUDA 策略与 PhiFlow Mesh 运行两个完整 0.025 s 区间（5,000 步）。策略均为新建未训练权重；实际验证范围与科学限界见 Release 说明。

早先的 [CUDA 12.6 v1 版本](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v1) 保留原镜像 SHA-256 `9d848dea6e1124069eea043ff85806bedad4d28ed7c99b5c68914dbc4e54669a`。它的镜像内部自有文档仅有英文，保留该版本以便复现。

## 早期 CUDA 12.6 v1 版本

[CUDA 12.6 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v1) 将一份 SIF 分为三段。无需登录即可下载；先分别校验，再依序拼合并校验整镜像：

```sh
curl -fL -o cu126-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-00
curl -fL -o cu126-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-01
curl -fL -o cu126-part-02 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-02
printf '%s  %s\n' 903140e1c12de6d7ab50b4c1ce09fbf31e532b770d58c65368f48066591fe9fd cu126-part-00 6342ab5425c4ff54120d3b82891c6ba16dbcf5680ae5bb5389f405dc23a70c7d cu126-part-01 e8ce68e2f020165e2d4d822d1ddad30466ca9d0ef88f0971a5503ca9de605c7c cu126-part-02 | sha256sum -c -
cat cu126-part-00 cu126-part-01 cu126-part-02 > flow-common-cu126.sif
printf '%s  %s\n' 9d848dea6e1124069eea043ff85806bedad4d28ed7c99b5c68914dbc4e54669a flow-common-cu126.sif | sha256sum -c -
```

该版使用 PyTorch `2.11.0+cu126` 与 CUDA 12.6 运行依赖。已通过 CPU 角色、单节点双进程 MPI、驱动 `560.35.05` 的 RTX 4060 Ti 上 FP64 CUDA 反传和固定两帧未训练 LaPON 前向。另在外绑应用源码及 CUDA 12 cuDSS/nvmath 后，工程运行完成 GPU 策略与 CPU Nek CFD 的两次真实反馈（408 个原生步），以及另一条同进程 GPU PhiFlow 与 GPU 策略的两个 0.025 s 区间（共 5,000 步）。这两条运行使用此准确 v1 镜像，只证明有限接口运行，不证明 CFD 精度、训练模型容量或控制收益。

## CUDA 13 版本

保留的 [CUDA 13 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261203-sif-v1) 有两段，按原身份下载和校验：

```sh
curl -fL -o release-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-00
curl -fL -o release-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-01
printf '%s  %s\n' bd2d0da1da637e82406257bf0646d2aa9a0f7c0003cb2f2fad8c7986b4659450 release-part-00 9f6574f364b215231cb653f58b6bcb03006bd8609b683400c73a97fbc0c9fc1c release-part-01 | sha256sum -c -
cat release-part-00 release-part-01 > flow-common-cu13.sif
printf '%s  %s\n' 941b96dba4055d635f2dd3a3996ce168ef0b630c1c91c9c6c6e235337f0fc2b8 flow-common-cu13.sif | sha256sum -c -
```

原两段分别为 `1,677,721,600` 和 `1,677,213,696` 字节。2026-12-06 已无登录取回、校验两段与整镜像，并通过 CPU 冒烟检查。旧候选还曾通过 CPU 导入、单节点双进程 MPI，以及 AI 角色启动器下的 CUDA/cuDSS 冒烟检查；其宿主驱动要求与 CUDA 12.6 版本不同。

## 使用与适用范围

任一镜像的 CPU 角色可用 `apptainer exec --cleanenv IMAGE /opt/cfd/bin/python /opt/recipe/smoke_cpu.py` 检查。单 GPU 主机的 AI 角色可用 `apptainer exec --cleanenv --nv --env CUDA_VISIBLE_DEVICES=0 IMAGE /opt/ai/bin/python /opt/recipe/check_ai_environment.py --require-cuda` 检查；多 GPU 主机应按实际分配设置设备可见性。应用源码和数据由使用者自行绑定。镜像内含 `/PUBLIC_README.md`、`/THIRD_PARTY_NOTICES.md`、`/licenses/` 下的组件声明和包许可元数据；参见[第三方声明](THIRD_PARTY_NOTICES.md)。未验自定义 CUDA 扩展编译。环境启动成功不证明特定应用的科学正确性。GHCR 尚未发布，此处的公开 Release 是可用下载入口。
