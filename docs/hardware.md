# Systems Engineering Programme 

*Hardware Procurement Specifications*

1. Procurement Objective

This document defines the hardware requirements for selecting a laptop to support the Systems Engineering Programme.

The procurement priorities are GPU capability, sustained performance, upgradeability, and reliability—not gaming aesthetics or display refresh rates.

An NVIDIA RTX 4060 Laptop GPU with 8 GB of dedicated VRAM is mandatory. Lower-tier GPUs and configurations with less than 8 GB of dedicated VRAM are not acceptable substitutes.

2. Approved Target Specifications

Component| Minimum Acceptable| Preferred Target
GPU| NVIDIA RTX 4060 Laptop, 8 GB VRAM| RTX 4060 Laptop, 8 GB VRAM, higher TGP
RAM| 16 GB DDR5| 32 GB DDR5
CPU| Intel Core i7 H-series / AMD Ryzen 7 HS| Intel Core i7/i9 HX or AMD Ryzen 7/9 HS/HX
Storage| 512 GB NVMe SSD| 1 TB NVMe SSD
Memory Upgrade| Upgradeable RAM| Two accessible RAM slots
Cooling| Effective dual-fan cooling| Strong sustained cooling

The minimum configuration defines the acceptance threshold. The preferred configuration represents the procurement target when the available budget permits.

3. Additional Technical Requirements

The following requirements establish additional criteria for model evaluation and purchasing verification.

Area| Requirement
GPU Power| Prefer a 100–115 W TGP configuration or higher
GPU Architecture| NVIDIA Ada Lovelace
GPU Memory| 8 GB dedicated GDDR6
RAM Upgrade Capacity| Prefer support for up to 64 GB
Storage Expansion| Prefer two M.2 NVMe slots
Cooling| Independent CPU and GPU cooling capability
Networking| Gigabit Ethernet and Wi-Fi 6 or better
Operating System| Linux compatibility, preferably with Ubuntu support
Power Adapter| Original manufacturer-rated power adapter

3.1. GPU Power and Sustained Performance

RTX 4060 Laptop GPUs are available in different power configurations. Some manufacturers advertise maximum power figures of up to 140 W when Dynamic Boost is included.

However, a higher advertised TGP does not guarantee proportionally higher real-world performance. Actual performance depends on GPU power limits, cooling capacity, firmware configuration, and sustained thermal behavior.

Laptop comparisons must therefore evaluate:

- Advertised GPU TGP, including whether the figure incorporates Dynamic Boost.
- Sustained GPU power under demanding workloads.
- GPU temperatures and thermal throttling.
- Cooling performance during extended CPU and GPU workloads.
- Benchmark results from comparable RTX 4060 Laptop configurations.

The objective is to select a laptop that maintains reliable performance during extended CUDA development, GPU benchmarking, numerical computing, and AI infrastructure experiments.

4. Laptop Families to Prioritize

The following laptop families are candidates for evaluation. Individual models and configurations must satisfy the approved hardware requirements before they can be shortlisted.

4.1. Lenovo Legion 5

Evaluation priority: Cooling and sustained performance.

Consider configurations with an RTX 4060 8 GB GPU, a suitable H-series or HX processor, upgradeable DDR5 memory, and sufficient NVMe storage.

4.2. ASUS TUF Gaming A15

Evaluation priority: Performance and value.

Prioritize configurations with an RTX 4060 8 GB GPU, effective dual-fan cooling, upgradeable memory, and a sufficiently high GPU power limit.

4.3. Acer Predator Helios Neo 16

Evaluation priority: Higher-power GPU configurations.

Evaluate configurations with RTX 4060 8 GB graphics, HX processors, effective cooling, and accessible memory and storage expansion.

4.4. Dell G15

Evaluation priority: CPU performance and dedicated cooling.

Consider configurations with RTX 4060 8 GB graphics, HX processors, upgradeable RAM, and sufficient cooling capacity for sustained workloads.

These families are evaluation candidates, not automatic purchasing recommendations. Exact model numbers and hardware configurations must be verified.

5. Candidate Evaluation and Scoring

Every shortlisted laptop will be evaluated using the following weighted criteria.

Evaluation Criterion| Weight
GPU Performance and TGP| 30%
Cooling and Sustained Performance| 25%
CPU Performance| 15%
RAM and Upgradeability| 12%
Storage and Expansion| 8%
Build Quality and Warranty| 10%
Total| 100%

The RTX 4060 8 GB requirement is a mandatory eligibility condition, not a weighted preference. Any laptop that fails this requirement must be rejected regardless of its evaluation score.

The scoring framework distinguishes configurations that use the same GPU but differ in power limits, cooling designs, upgrade options, and overall reliability.

6. Purchase Verification Checklist

Before purchasing a shortlisted laptop, verify the following requirements:

- [ ] Confirm the actual NVIDIA RTX 4060 Laptop GPU.
- [ ] Confirm 8 GB of dedicated GDDR6 VRAM.
- [ ] Verify the GPU TGP and Dynamic Boost configuration.
- [ ] Confirm the installed RAM capacity and DDR5 specification.
- [ ] Verify the number of accessible RAM slots and maximum supported memory.
- [ ] Confirm the SSD capacity and available M.2 expansion slots.
- [ ] Evaluate CPU and GPU cooling performance under sustained workloads.
- [ ] Verify Linux compatibility and NVIDIA driver support.
- [ ] Confirm that the original manufacturer-rated power adapter is included.
- [ ] Verify warranty coverage, duration, and return conditions.
- [ ] Confirm the exact model number and hardware configuration before payment.

7. Purchasing Policy

All procurement decisions must follow these rules:

1. An NVIDIA RTX 4060 Laptop GPU with 8 GB of dedicated VRAM is mandatory.
2. Configurations with less than 16 GB RAM are unacceptable unless the seller provides an agreed upgrade before delivery.
3. 32 GB RAM and 1 TB NVMe storage are preferred.
4. GPU power configuration and sustained cooling performance must be evaluated before selecting a model.
5. Upgradeability and long-term reliability take priority over cosmetic features.
6. A lower purchase price does not justify compromising mandatory GPU requirements.
7. Every shortlisted configuration must be verified against the manufacturer's specifications and the seller's actual product configuration.

8. Final Procurement Target

The preferred procurement configuration is:

Component| Target
GPU| NVIDIA RTX 4060 Laptop, 8 GB GDDR6
GPU Power| Higher-TGP configuration with strong sustained performance
RAM| 32 GB DDR5, upgradeable to 64 GB where supported
CPU| Intel Core i7/i9 HX or AMD Ryzen 7/9 HS/HX
Storage| 1 TB NVMe SSD
Memory Slots| Two accessible RAM slots
Storage Expansion| Preferably two M.2 NVMe slots
Cooling| Effective dual-fan cooling with strong sustained thermal performance
Operating System| Linux-compatible, with NVIDIA CUDA support

Purchasing Principle

Select the strongest and most reliable RTX 4060 8 GB configuration within the approved budget. Prioritize 32 GB RAM, 1 TB NVMe storage, high sustained GPU performance, effective cooling, and good upgradeability.

This specification serves as the fixed procurement baseline for comparing laptop models and evaluating purchasing options for the Systems Engineering Programme.
