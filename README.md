# Flow Common Runtime SIF

This repository distributes two versioned Linux amd64 Apptainer SIF variants with separate CPU CFD and CUDA AI Python environments. They contain general runtime libraries, not project source code, datasets, trained weights, or credentials. Optional nvmath/cuDSS sparse-direct libraries are supplied separately by the user.

## CUDA 12.6 variant for compatible RTX 4060 hosts

The [CUDA 12.6 Release](https://github.com/alanZee/flow-common-runtime/releases/tag/20261207-cu126-sif-v1) contains three parts of one SIF. Download without signing in, verify each part, then assemble and verify the image:

```sh
curl -fL -o cu126-part-00 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-00
curl -fL -o cu126-part-01 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-01
curl -fL -o cu126-part-02 https://github.com/alanZee/flow-common-runtime/releases/download/20261207-cu126-sif-v1/cu126-part-02
printf '%s  %s\n' 903140e1c12de6d7ab50b4c1ce09fbf31e532b770d58c65368f48066591fe9fd cu126-part-00 6342ab5425c4ff54120d3b82891c6ba16dbcf5680ae5bb5389f405dc23a70c7d cu126-part-01 e8ce68e2f020165e2d4d822d1ddad30466ca9d0ef88f0971a5503ca9de605c7c cu126-part-02 | sha256sum -c -
cat cu126-part-00 cu126-part-01 cu126-part-02 > flow-common-cu126.sif
printf '%s  %s\n' 9d848dea6e1124069eea043ff85806bedad4d28ed7c99b5c68914dbc4e54669a flow-common-cu126.sif | sha256sum -c -
```

This variant uses PyTorch 2.11.0+cu126 and official CUDA 12.6 Python dependencies. The completed SIF passed its CPU role check and single-node two-rank MPI check; on a host with an NVIDIA 560.35.05 driver and RTX 4060 Ti, CUDA FP64 backward and the fixed two-frame, untrained LaPON consumer passed. These are runtime and interface checks, not CFD or model-accuracy results. The CUDA 13 release's external cuDSS result does not qualify this variant's optional cuDSS binding.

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

For either assembled image, use `apptainer exec --cleanenv IMAGE /opt/cfd/bin/python /opt/recipe/smoke_cpu.py` for the CPU role. On a compatible GPU host, use `apptainer exec --cleanenv --nv --env CUDA_VISIBLE_DEVICES=0 IMAGE /opt/ai/bin/python /opt/recipe/check_ai_environment.py --require-cuda` on a one-GPU host for the AI role. Bind your own application source and data. The images do not promise custom CUDA extension compilation. Each SIF contains `/PUBLIC_README.md`, `/THIRD_PARTY_NOTICES.md`, component notices under `/licenses/`, and package license metadata. See [third-party notices](THIRD_PARTY_NOTICES.md). Runtime startup does not establish scientific accuracy or compatibility with a particular application. The GHCR tag has not been published; these public Releases are the download channel.
