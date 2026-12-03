# Flow Common Runtime SIF

This repository distributes one Linux amd64 Apptainer SIF with separate CPU CFD and CUDA AI Python environments. It contains general runtime libraries, not project source code, datasets, trained weights, or credentials. Its optional nvmath/cuDSS sparse-direct dependency is supplied separately by the user.

The image is distributed through GHCR as an Apptainer ORAS artifact. Once the release is published and made public, retrieve it with:

```sh
apptainer pull flow-common.sif oras://ghcr.io/alanzee/flow-common-runtime-sif-20261203:20261203-sif-v1
sha256sum flow-common.sif
```

Expected SHA-256: `941b96dba4055d635f2dd3a3996ce168ef0b630c1c91c9c6c6e235337f0fc2b8`.

For basic role checks:

```sh
apptainer exec --cleanenv flow-common.sif /opt/cfd/bin/python --version
apptainer exec --cleanenv --nv flow-common.sif /opt/ai/bin/python --version
```

Use a compatible host NVIDIA driver for the AI role. Bind your own application source and data. The image does not promise that custom CUDA extensions can be compiled. The image contains `/PUBLIC_README.md`, `/THIRD_PARTY_NOTICES.md`, and component notices under `/licenses/` and package locations. See [third-party notices](THIRD_PARTY_NOTICES.md) for the license inventory. Successful runtime startup does not establish scientific accuracy or compatibility with a particular application.
