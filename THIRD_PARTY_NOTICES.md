# Third-party notices

This image contains Ubuntu packages, Open MPI 4.1.4, and Python packages in `/opt/cfd` and `/opt/ai`. Exact installed versions are available in `/opt/recipe/` and through each interpreter's package metadata. The source-derived Open MPI license is retained at `/licenses/OpenMPI-4.1.4-LICENSE`.

Python distributions retain their bundled `*.dist-info/licenses/` or package-level license files, including PyTorch and the NVIDIA CUDA, cuDNN, and cuSPARSELt runtime packages. Cloudpickle 3.1.1's upstream license is retained at `/licenses/cloudpickle-3.1.1-LICENSE`. Ubuntu package notices remain under `/usr/share/doc/`.

NVIDIA components are governed by their own bundled license files. This image includes runtime libraries for CUDA 13 and related packages; the original package notices remain in place. The optional cuDSS/nvmath packages are not included.
