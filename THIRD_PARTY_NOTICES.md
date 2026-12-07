# Third-party notices

Both SIF variants contain Ubuntu packages, Open MPI 4.1.4, and Python packages in `/opt/cfd` and `/opt/ai`. Exact installed versions are available in each SIF under `/opt/recipe/` and through Python package metadata. The source-derived Open MPI license is retained at `/licenses/OpenMPI-4.1.4-LICENSE`.

Python distributions retain their bundled `*.dist-info/licenses/` or package-level license files, including PyTorch and the NVIDIA CUDA, cuDNN, and cuSPARSELt runtime packages. Cloudpickle 3.1.1's upstream license is retained at `/licenses/cloudpickle-3.1.1-LICENSE`. Ubuntu package notices remain under `/usr/share/doc/`.

The 2026-12-03 SIF contains CUDA 13 runtime packages. The separate 2026-12-07 SIF uses the official PyTorch 2.11.0+cu126 wheel set and CUDA 12.6 dependencies. Its installed package list is `/opt/recipe/ai-pip-freeze-cu126.txt`, and the downloaded wheel hashes are `/opt/recipe/cu126-wheel-manifest.sha256`. NVIDIA components are governed by their bundled license terms. Optional cuDSS/nvmath packages are not included in either SIF.
