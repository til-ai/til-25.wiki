# Architecture

Understand how the software and hardware infrastructure behind TIL-AI is designed.

## Intro

This information is not crucially important for participants to know, so if you're in a hurry, you can skip this one. However, understanding how the system works and its specifications can help you make better decisions about how to design your solutions.

We'll give a brief overview of how the software and hardware for this year's TIL-AI are designed.

## Server architecture

the ports and endpoints, etc todo

## Hardware specifications

The online development environment on the Vertex AI Workbench gives each team access to a Linux virtual machine with:

- [n1-standard-8](https://cloud.google.com/compute/docs/general-purpose-machines#n1_machine_types) (8 cores, 30 GB RAM)
- Nvidia Tesla T4 (16 GB VRAM)
- 500 GB Disk space (150GB on the boot disk, and 350GB on the data disk mounted at `/home/jupyter/`)

In the Semifinals and Finals, teams will have access to a Linux machine with:

- Intel Core i7-14700KF
- 32 GB RAM
- Nvidia RTX 5070 Ti
- 1 TB disk space
- Ubuntu 24.04
- CUDA 12.8

> [!TIP]
> It's probably not a good idea to find the absolute largest possible models during Qualifiers, because come Semifinals and Finals, all your models need to run simultaneously on the hardware provided. Be sure to test your submissions to ensure they all fit into the available VRAM of your machine.

The GPU for Semifinals and Finals is based on the new [Blackwell](https://en.wikipedia.org/wiki/Blackwell_(microarchitecture)) architecture, which uses **CUDA 12.8**. Be careful about adjusting low-level configurations that depend on specific driver versions or hardware &mdash; your images in Qualifiers, running on the online environment, might not work seamlessly on Finals hardware, and you might not have enough time to fix it.
