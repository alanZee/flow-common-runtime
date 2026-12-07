# Third-party notices

Both SIF variants contain Ubuntu packages, Open MPI 4.1.4, and Python packages in `/opt/cfd` and `/opt/ai`. Exact installed versions are available in each SIF under `/opt/recipe/` and through Python package metadata. The source-derived Open MPI license is retained at `/licenses/OpenMPI-4.1.4-LICENSE`.

Python distributions retain their bundled `*.dist-info/licenses/` or package-level license files, including PyTorch and the NVIDIA CUDA, cuDNN, and cuSPARSELt runtime packages. Cloudpickle 3.1.1's upstream license is retained at `/licenses/cloudpickle-3.1.1-LICENSE`. Ubuntu package notices remain under `/usr/share/doc/`.

The 2026-12-03 SIF contains CUDA 13 runtime packages. The separate 2026-12-07 SIF uses the official PyTorch 2.11.0+cu126 wheel set and CUDA 12.6 dependencies. Its installed package list is `/opt/recipe/ai-pip-freeze-cu126.txt`, and the downloaded wheel hashes are `/opt/recipe/cu126-wheel-manifest.sha256`. NVIDIA components are governed by their bundled license terms. Optional cuDSS/nvmath packages are not included in either SIF.

---

# 中文：第三方声明

两种 CUDA 运行环境的 SIF 都包含 Ubuntu 软件包、Open MPI 4.1.4，以及 `/opt/cfd` 和 `/opt/ai` 中的 Python 包。实际安装版本可在各镜像的 `/opt/recipe/` 和 Python 包元数据中查询。源码构建的 Open MPI 许可保留在 `/licenses/OpenMPI-4.1.4-LICENSE`。

Python 分发包保留其随包 `*.dist-info/licenses/` 或包目录下的许可文件，包括 PyTorch 及 NVIDIA CUDA、cuDNN、cuSPARSELt 运行包。Cloudpickle 3.1.1 的上游许可保留在 `/licenses/cloudpickle-3.1.1-LICENSE`，Ubuntu 包声明保留在 `/usr/share/doc/`。

2026-12-03 的 SIF 包含 CUDA 13 运行依赖。2026-12-07 的 CUDA 12.6 镜像使用官方 PyTorch `2.11.0+cu126` wheel 及 CUDA 12.6 依赖；安装清单见 `/opt/recipe/ai-pip-freeze-cu126.txt`，下载 wheel 的哈希见 `/opt/recipe/cu126-wheel-manifest.sha256`。双语 v2 只更新自有说明，保留原第三方许可。NVIDIA 组件适用其随包许可条款。镜像不包含可选的 cuDSS/nvmath 包。
