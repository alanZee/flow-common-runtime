# Flow Common Runtime SIF

This repository is the public distribution entry for one Linux amd64 Apptainer SIF with separate CPU CFD and CUDA AI Python environments. It contains general runtime libraries, not project source code, datasets, trained weights, or credentials. Its optional nvmath/cuDSS sparse-direct dependency is supplied separately by the user.

Status on 2026-12-06: the sanitized SIF candidate passed CPU import, single-node two-rank MPI with the isolated launcher, and CUDA/cuDSS smoke checks through the AI role launcher. Its two parts are available from the [public Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261203-sif-v1). The GHCR tag has not been published.

Download the two Release parts without signing in, verify each part, then assemble and verify the SIF:

```sh
curl -fL -o release-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-00
curl -fL -o release-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261203-sif-v1/release-part-01
printf '%s  %s\n' bd2d0da1da637e82406257bf0646d2aa9a0f7c0003cb2f2fad8c7986b4659450 release-part-00 9f6574f364b215231cb653f58b6bcb03006bd8609b683400c73a97fbc0c9fc1c release-part-01 | sha256sum -c -
cat release-part-00 release-part-01 > flow-common.sif
printf '%s  %s\n' 941b96dba4055d635f2dd3a3996ce168ef0b630c1c91c9c6c6e235337f0fc2b8 flow-common.sif | sha256sum -c -
```

The parts are 1,677,721,600 and 1,677,213,696 bytes, respectively. On 2026-12-06, an anonymous download of both parts, all three SHA-256 checks, and the CPU smoke below passed. GHCR ORAS pull remains unavailable until that package is published.

For basic role checks:

```sh
apptainer exec --cleanenv flow-common.sif /opt/cfd/bin/python --version
apptainer exec --cleanenv flow-common.sif /opt/cfd/bin/python /opt/recipe/smoke_cpu.py
apptainer exec --cleanenv --nv flow-common.sif /opt/ai/bin/python --version
```

Use a compatible host NVIDIA driver for the AI role. Bind your own application source and data. The image does not promise that custom CUDA extensions can be compiled. The image contains `/PUBLIC_README.md`, `/THIRD_PARTY_NOTICES.md`, and component notices under `/licenses/` and package locations. See [third-party notices](THIRD_PARTY_NOTICES.md) for the license inventory. Successful runtime startup does not establish scientific accuracy or compatibility with a particular application.
