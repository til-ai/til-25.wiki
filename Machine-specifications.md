# Machine specifications

This page gives some specifications for the machines on which your models will run.

|                      | Qualifiers                         | Semifinals and Finals                           |
| -------------------- | ---------------------------------- | ----------------------------------------------- |
| **Machine type**     | Virtual                            | Physical                                        |
| **CPU**              | Intel CPU with 8 logical CPU cores | Intel Core i7-14700KF with 28 logical CPU cores |
| **RAM**              | 30 GB                              | 32 GB                                           |
| **GPU**              | Nvidia Tesla T4 with 16 GB VRAM    | Nvidia RTX 5070 Ti with 16 GB VRAM              |
| **Disk space**       | 350 GB, excluding 150 GB boot disk | 1 TB                                            |
| **Operating system** | Debian 11                          | Ubuntu 24.04 LTS                                |
| **CUDA version**     | 12.4                               | 12.8                                            |

> [!TIP]
> You may be tempted to use the absolute largest possible models for Qualifiers. However, note that for Semifinals and Finals, all your models need to run **simultaneously** on the hardware provided. Take care to ensure that they all fit into the available VRAM of your machine at the same time.  
> You may opt to swap out your Qualifiers models for smaller ones in preparation for Finals, but note that extra models will require additional effort to train and test.  

> [!WARNING]
> The GPU for Semifinals and Finals is based on the [Blackwell](https://en.wikipedia.org/wiki/Blackwell_(microarchitecture)) architecture, while the GPU provided by the online development environment is based on the [Turing](https://en.wikipedia.org/wiki/Turing_(microarchitecture)) architecture. Be careful about making your code dependent on specific hardware or driver versions&mdash;your images in Qualifiers, running on the online environment, may not work seamlessly on Finals hardware, and you may not have enough time to fix them.
