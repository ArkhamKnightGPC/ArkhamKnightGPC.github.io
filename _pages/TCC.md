---
layout: archive
title: ""
permalink: /TCC/
author_profile: true
redirect_from:
  - /TCC
---

## Design of a Loosely-Coupled SHA-3 Coprocessor in a RISC-V SoC for the CROSS Post-Quantum Signature Scheme

Once the access to practical quantum computers becomes available, classical asymmetric cryptographic algorithms will become vulnerable. The transition to post-quantum cryptography is a highly relevant engineering challenge with the National Institute of Standards and Technology (NIST) working towards standards for post-quantum cryptography and European Union countries planning to transition all of their security systems by 2035. In this context, offloading tasks from application code into dedicated hardware architectures is often necessary to meet real-time application requirements in resource constrained embedded systems. Due to large deployments of smart devices, hardware architectures targeting cryptographic primitives, such as the Secure Hash Algorithm-3 (SHA-3), have emerged as an effective compromise between the flexibility of software implementations and the high data throughputs of hardware implementations.

SHA-3 functions are an important computational bottleneck in many post-quantum cryptographic algorithms, such as the CROSS digital signature scheme. In this monograph, we present LOCO-SHA3, a LOosely-COupled data-stream coprocessor for SHA-3 functions and a specialized variant, called LOCO-SHAKE, for SHA-3 extendable-output functions. Both architectures have been validated against a reference C implementation of the SHA-3 functions through intensive testing with pseudo-random stimuli. To provide evidence for the practical application of the designed coprocessor, the LOCO-SoC system was developed for the execution of a hardware-accelerated version of the CROSS reference implementation. Hardware performance metrics collected on Artix-7 FPGA experiments show that LOCO-SHAKE provides speedups ranging from 9.05x to 15.58x with the -Os optimization flag and from 10.12x to 18.09x with the -O2 optimization flag for standalone SHAKE128 and SHAKE256 executions, as well as overall speedups of 1.42x with -Os and 1.49x with -O2 for the CROSS RSDP variant, and 1.14x with -Os  and 1.19x with -O2 for the RSDP(G) variant in a reduced parameter set.


<figure style="text-align: center; background-color: rgba(255, 255, 255, 0.92); padding: 16px; border-radius: 8px; border: 1px solid rgba(128, 128, 128, 0.2);">
  <img src="/images/shake_performance_metrics.svg" alt="SHAKE128 and SHAKE256 performance metrics" style="width: 100%; max-width: 900px;">
  <figcaption style="color: #333; margin-top: 8px;"><em>Figure 1: Active clock cycles and retired instructions for SHAKE128 and SHAKE256.</em></figcaption>
</figure>

### Useful links and resources

- [Project monograph](https://arkhamknightgpc.github.io/files/graduation_project_monograph.pdf)
- [Presentation slides (in Brazilian portuguese)](https://arkhamknightgpc.github.io/files/graduation_project_slides_pt.pdf)
- [Project video presentation (in Brazilian portuguese)](https://www.youtube.com/watch?v=GtrT2ZeNkOk)
- [Github repository for the LOCO-SHA3 coprocessor](https://github.com/ArkhamKnightGPC/LOCO-SHA3)
- [Github repository for the LOCO-SoC system](https://github.com/ArkhamKnightGPC/LOCO-SoC)
