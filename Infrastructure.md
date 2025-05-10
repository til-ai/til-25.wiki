This page details the hardware and software infrastructure on which TIL-AI is hosted.

- [Hardware details](#hardware-details)
  - [A note on picking models](#a-note-on-picking-models)
- [Software details](#software-details)
  - [Why build separate Docker images for each task?](#why-build-separate-docker-images-for-each-task)

## Hardware details

Below are the hardware specifications of the machines on which your models will run.

|                          | Qualifiers                         | Semifinals and Finals                           |
| ------------------------ | ---------------------------------- | ----------------------------------------------- |
| **Machine type**         | Virtual                            | Physical                                        |
| **CPU**                  | Intel CPU with 8 logical CPU cores | Intel Core i7-14700KF with 28 logical CPU cores |
| **RAM**                  | 30 GB                              | 32 GB                                           |
| **GPU**                  | Nvidia Tesla T4 with 16 GB VRAM    | Nvidia RTX 5070 Ti with 16 GB VRAM              |
| **Disk space**           | 350 GB, excluding 150 GB boot disk | 1 TB                                            |
| **Operating system**     | Debian 11                          | Ubuntu 24.04 LTS                                |
| **CUDA Toolkit version** | 11.8                               | 12.8                                            |

> [!WARNING]
> The GPU for Semifinals and Finals is based on the [Blackwell](https://en.wikipedia.org/wiki/Blackwell_(microarchitecture)) architecture, while the GPU provided by the online development environment is based on the [Turing](https://en.wikipedia.org/wiki/Turing_(microarchitecture)) architecture. Be careful about making your code dependent on specific hardware or driver versions&mdash;your images in Qualifiers, running on the online environment, may not work seamlessly on Finals hardware, and you may not have enough time to fix them.

### A note on picking models

You may be tempted to use the absolute largest possible models for Qualifiers. However, for Semifinals and Finals, all your models need to run **simultaneously** on the hardware provided. Take care to ensure that they all fit into the available VRAM of your machine at the same time.

You may opt to swap out your Qualifiers models for smaller ones in preparation for Finals, but note that extra models will require additional effort to train and test.

## Software details

For qualifiers, we use [Vertex AI online prediction](https://cloud.google.com/vertex-ai/docs/predictions/get-online-predictions) to obtain predictions from your containers for each test data sample. A [Vertex AI Endpoint](https://cloud.google.com/vertex-ai/docs/general/deployment) is created from each submitted container, and HTTP requests are made to that endpoint to trigger prediction.

For finals, all your containers for each task will be run simultaneously on our physical machine. A central server will communicate with them in response to real-time events.

### Why build separate Docker images for each task?
In short: without it, dependency management becomes incredibly painful.

Your code for every task is not guaranteed to be compatible with the same version of every dependency you need. For instance, your CV model may depend on CUDA 11.3, while your ASR model requires CUDA 12.0. Participants in past years suffered many a headache brought on by such complications, distracting from the central point of TIL-AI as an *artificial intelligence* competition.

Separating each task into its own container allows you, the participant, to use different versions of Python packages, Linux packages, libraries, CUDA, etc. for each task if necessary. This saves you the time and effort of figuring out how to make your models for every task run on the same versions of every dependency&mdash;an inconvenient undertaking at best, and an impossible one at worst.
