# Hardware catalog

> Status as of 2026-12-04 (code checked) · Sources: pick-your-ai-hardware, pick-your-ai-research, Dec 1 all-hands · Visibility: private-derived

## What it is

The hardware side of the catalog:
- GPUs and other accelerators from all vendors
- PC build parts (CPU, motherboard, RAM, power supply, case, cooling)
- prebuilt systems and cloud compute

Each record carries specs, dated prices and GPU-hour rates, and benchmark measurements linked to the hardware.

## What exists today

- **The repo has only a README and a LICENSE** (README created 2026-12-02, LICENSE added 2026-12-03).
- Existing research is in the research repo. The **16 NVIDIA accelerator records** are catalog proposals `catalog/proposals/t2-compute-nvidia-*.json` (kind `accelerator`, recounted 2026-12-04). [`research/T2-infrastructure/`](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/research/T2-infrastructure/README.md) holds the prose research, rules and measurements. The hardware README puts the records in the wrong folder ([hardware README](https://github.com/Pick-Your-AI/pick-your-ai-hardware/blob/main/README.md)).
- The contract has kinds like `accelerator`, `compute_profile` and `hosting_platform`. It has **no PC-part kinds** (CPU, motherboard and so on).

## Planned work

Issues in `internal-discussion` (members only):
- #45 add PC build component types
- #46 add missing accelerator spec fields
- #47 add non-NVIDIA accelerator records
- #48 record retail prices and GPU-hour rates
- #49 link benchmarks to catalog items
- #24 hardware vendor research (CES)

## Who leads

**Luigi** leads. At the Dec 1 all-hands, Luigi and **LARS** were named to lead hardware vendor research. The team also includes zwright, casualsmoker, Apple Techie and the Hardware & Infrastructure team.

## Open problems

- **#45 conflicts with the frozen contract.** v1 fixes 29 kinds. Adding PC parts needs a new contract version through research #40, and no one has planned that.
- There is no vendor-research template or record format yet.
- Price data needs source rights. The pipeline's CES check found three exhibitor sources unusable, mainly because none offered a verified product feed with clear rights ([pilot](https://github.com/Pick-Your-AI/pick-your-ai-catalog-pipeline/blob/main/docs/pilots/ces-2027-source-qualification.md)). The research handoff also excludes GPUs.io data from the product ([DATA_INTEGRATION](https://github.com/Pick-Your-AI/pick-your-ai-website/blob/main/docs/DATA_INTEGRATION.md) section 8).
- It is unclear how vendor research for CES (#24) turns into catalog records before January.

## Start here

Read the README, then the `accelerator` kind in the [contract components doc](https://github.com/Pick-Your-AI/pick-your-ai-research/blob/main/contracts/v1/docs/COMPONENTS.md). Ask Luigi which of #46–#48 is open.

## Originals

- [pick-your-ai-hardware/README.md](https://github.com/Pick-Your-AI/pick-your-ai-hardware/blob/main/README.md) (2026-12-02)
