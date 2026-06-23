# SoCbook Guide

SoC/DRAM/AXI/NAND 학습 내용을 하나의 정적 가이드북으로 정리한 포트폴리오 문서입니다.

## View

- GitHub Pages: https://woolearning.github.io/socbook-guide/
- Local entry: `index.html`

## Preview

![SoCbook overview](preview/socbook-overview.png)

![AXI DMA guide](preview/socbook-axidma.png)

![DRAM controller guide](preview/socbook-dram-controller.png)

![DRAM bank hierarchy](preview/socbook-bank-hierarchy.png)

### AXI DMA Preview Candidates

- [Chapter map](preview/socbook-axidma-chapter-map.png)
- [Driver mental model](preview/socbook-axidma-driver-model.png)
- [Architecture blocks](preview/socbook-axidma-architecture.png)
- [Burst timing simulation](preview/socbook-axidma-burst-timing.png)
- [AXI-Stream pipeline](preview/socbook-axidma-stream-pipeline.png)
- [Scatter-Gather simulation](preview/socbook-axidma-scatter-gather.png)
- [CSR memory map](preview/socbook-axidma-csr-map.png)

## Topics

- SoC overview and semiconductor categories
- RTL/IP reading flow
- AMBA bus: APB, AHB, AXI-Lite, AXI-Stream, AXI-Full
- AXI DMA and transaction timing
- DRAM controller, DDR3 timing, bank/row-buffer/refresh
- NAND controller and FTL
- Verification, integration, backend, and accelerator context

## Notes

This repository is the deployable static-site output of the local SoCbook workspace.
Ongoing source editing continues in the main SoCbook guide workspace.
