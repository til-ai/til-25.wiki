Once your source code is ready for testing and submission, your first step is to use Docker to build your model image.

**Contents**
- [Prerequisites](#prerequisites)
- [Configure your build](#configure-your-build)
  - [About Docker](#about-docker)
  - [Managing your dependencies](#managing-your-dependencies)
  - [Offlining your image](#offlining-your-image)
  - [Writing your `Dockerfile`](#writing-your-dockerfile)
- [Build your image](#build-your-image)
- [For power users](#for-power-users)
- [Further reading](#further-reading)

## Prerequisites

You should already have set up your Vertex AI Workbench.

You should also have code and models that are ready to be tested or submitted.

It might be helpful for you to understand why you're doing these steps, and how they relate to the overall architecture of the TIL-AI system. You can read about this in [Architecture](Architecture).

## Configure your build

**Overview**: We'll use Docker to containerize your code, dependencies, and assets (like model weights) into a Docker image.

<details>

<summary>Docker is a tool that helps you bundle everything your software needs to run into a single container that can be run anywhere. Expand this section to learn more.</summary>

### About Docker

**Containers** are lightweight, portable environments that run the same way everywhere, whether in your Vertex AI Workbench, on your laptop, or in the cloud. The foundation of every container is a Docker **image**, which is a blueprint for what the container should contain and how it should behave. A container is a running image &mdash; you can think of containers as instances of images.

You'll start with a `Dockerfile`, which describes how to build your image (such as which files to copy and which installation commands to run). You then **build** the image with `docker build`, give it a **tag** (a name and version), and **push** it to a container registry like Google Artifact Registry so others can access it. When you're ready to run your code, you run a container from that image with `docker run`. This makes Docker ideal for sharing, testing, and deploying code consistently across systems.

When Docker builds an image, you can think of it like you're creating a whole new computer with only what you need inside it. That means Docker needs to set it up with a base image, copy your files over, and run commands like `pip install` to install your dependencies. You tell Docker how to build your image in the `Dockerfile`.

[The TIL-AI Curriculum has a unit on Docker.](https://drive.google.com/drive/folders/1C-BP9-9_yfsV0AHtiIz-LM76FHoBTJh9?usp=sharing)

---

</details>

Each model you submit will be built into a separate Docker image, which will be run together and communicate via their exposed network endpoints.

<details>

<summary>The first thing to do is ensure your all your dependencies are listed in the correct <code>requirements.txt</code>.</summary>

### Managing your dependencies

Dependencies are the third-party packages you import, such as `pytorch` or `numpy`. Because Docker builds an entirely isolated image containing everything your code needs to run, you need to tell Docker which packages to install.

Your dependencies should be listed in `requirements.txt`. This is the standard way most Python package managers, like `pip`, track dependencies. Add your dependencies to this file, one per line. You can optionally specify specific versions.

```
fastapi==0.115.12
uvicorn[standard]==0.34.2
```

Remember that each of your model submissions are built into separate images. Hence, there's a separate `Dockerfile` and `requirements.txt` in each directory. If a dependency needs to be used in more than one image, you need to add it to every corresponding `requirements.txt`.

[Read more about the `requirements.txt` file.](https://www.freecodecamp.org/news/python-requirementstxt-explained/)

---

</details>

<details>

<summary>Next, check that nothing in your code pulls from the Internet, including model weights.</summary>

### Offlining your image

Your Docker container won't have access to the Internet when it's being evaluated, so make sure you download your model weights into your `src/` folder before building with Docker.

Here's an example. If you see something in your code like this, where you call `.from_pretrained()` using a model ID from Hugging Face, this won't work upon submission, because it can't access [huggingface.co](https://huggingface.co).

```Python
from transformers import AutoTokenizer, AutoModel

tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
model = AutoModel.from_pretrained("distilbert-base-uncased")
```

What you should instead do is download the weights locally to your `src/` directory. Run this *once* from somewhere else, like a Jupyter notebook for testing:

```Python
AutoTokenizer.from_pretrained("distilbert-base-uncased", cache_dir="src/models/distilbert-base-uncased")
AutoModel.from_pretrained("distilbert-base-uncased", cache_dir="src/models/distilbert-base-uncased")
```

After that, you should find your base weights inside your `src/models/` directory. Then, change your source code to reference the local file path instead of the model ID on Hugging Face.

```Python
tokenizer = AutoTokenizer.from_pretrained("src/models/distilbert-base-uncased")
model = AutoModel.from_pretrained("src/models/distilbert-base-uncased")
```

You can choose whichever filepath you like to save your model weights. However, we recommend naming the final folder `models/` because we've added this path to the template's `.gitignore`, which tells Git not to track it. You shouldn't commit large files like model weights, training data, and results to Git. You can, of course, choose whatever folder name you like and add it to `.gitignore` yourself.

---

</details>

<details>

<summary>You might also need to edit your <code>Dockerfile</code>.</summary>

### Writing your `Dockerfile`

The `Dockerfile` provides Docker with step-by-step instructions for building your image.

The `til-ai/til-25` template repository already provides a `Dockerfile` for each model. It uses a common base image for ML tasks, configures your environment, installs your dependencies, copies your `src/` directory, and starts your model server.

Here are some things you might wish to change:

* Use a different base image if the default one doesn't work for you by editing the `FROM` step.
* If you need to copy directories besides `src`, add another `COPY` step.
  * You should store model weights adjacent to `src/`, not inside it. We recommend `asr/models/` (which is already in `.gitignore`).

[Read more about `Dockerfile`.](https://docs.docker.com/build/concepts/dockerfile/)

---

</details>

## Build your image

**Overview**: Now that your build is configured, you're ready to build it.

You're now ready to build your Docker image. First, open a new terminal in your Vertex AI Workbench, then `cd` into the directory you want to build, such as `asr`, `ocr`, etc. Then, build the image using Docker with an image name and (optionally) an image tag. Your image name should follow the format `TEAM_ID-CHALLENGE`.

```bash
cd CHALLENGE
docker build -t TEAM_ID-CHALLENGE:TAG .    # Don't forget the period at the end.
docker build -t TEAM_ID-CHALLENGE .        # You can also build without a tag.
```

> [!IMPORTANT]
> Your image name must end with `-asr`, `-cv`, `-ocr`, or `-rl`. Otherwise, the model type can't be inferred and you'll get an error after submitting your model.

> [!TIP]
> Although tags are optional, they're a great way to keep track of your submissions. You can tag your models with a word, semantic version, or commit SHA, and Dex, your friendly neighborhood Discord bot, will include your image's tag in your team notifications.

Now, your images are built! If you run `docker image ls`, you should see your image appear:

```
REPOSITORY       TAG       IMAGE ID        CREATED         SIZE
my-team-ocr      latest    ac2e140d85b4    1 minute ago    188MB
```

The next step is to [test your image locally](Local-testing).

## For power users

Building, testing, and submitting your models on Vertex AI is the best option for the vast majority of participants. However, some power users may prefer training and building on their local machine. This section provides additional info for advanced usage.

The TIL-AI evaluator (to which you will need to submit your models for Qualifiers), runs on a 64-bit x86 system. If your local machine uses a different architecture (such as Mac computers with Apple Silicon), you need to pass `--platform linux/amd64` to the `docker build` CLI. You may also consider using `docker buildx`, which allows you to build for multiple platforms in a single command (e.g., one for submission and one for local testing).

If you choose to build your images locally, you need to take extra care while submitting them for evaluation. There's a separate section for power users in [Submitting models](Submitting-models).

## Further reading

* TIL-AI Curriculum unit on Docker: https://drive.google.com/drive/folders/1C-BP9-9_yfsV0AHtiIz-LM76FHoBTJh9
* Docker overview from Docker: https://docs.docker.com/get-started/docker-overview/
* `requirements.txt` explained: https://www.freecodecamp.org/news/python-requirementstxt-explained/
* Dockerfile overview: https://docs.docker.com/build/concepts/dockerfile/
* Building Docker images: https://docs.docker.com/get-started/docker-concepts/building-images/
* Docker multi-platform builds: https://docs.docker.com/build/building/multi-platform/
