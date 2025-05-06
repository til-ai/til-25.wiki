Learn how to build your models and code into Docker containers for testing or submission.

## Prerequisites

You should already have set up your Vertex AI Workbench.

You should also have code and models that are ready to be tested or submitted.

It might be helpful for you to understand why you're doing these steps, and how they relate to the overall architecture of the TIL-AI system. You can read about this in [Architecture](Architecture).

## Build your Docker image

**Overview**: We'll use Docker to containerize your code, dependencies, and assets (like model weights) into a Docker image.

<details>

<summary>Docker is a tool that helps you bundle everything your software needs to run into a single container that can be run anywhere. Expand this section to learn more.</summary>

### About Docker

**Containers** are lightweight, portable environments that run the same way everywhere, whether in your Vertex AI Workbench, on your laptop, or in the cloud. The foundation of every container is a Docker **image**, which is a blueprint for what the container should contain and how it should behave. A container is a running image &mdash; you can think of containers as instances of images.

You'll start with a `Dockerfile`, which describes how to build your image (such as which files to copy and which installation commands to run). You then **build** the image with `docker build`, give it a **tag** (a name and version), and **push** it to a container registry like Google Artifact Registry so others can access it. When you're ready to run your code, you run a container from that image with `docker run`. This makes Docker ideal for sharing, testing, and deploying code consistently across systems.

When Docker builds an image, you can think of it like you're creating a whole new computer with only what you need inside it. That means Docker needs to set it up with a base image, copy your files over, and run commands like `pip install` to install your dependencies. You tell Docker how to build your image in the `Dockerfile`.

[The TIL-AI Curriculum has a unit on Docker.](https://drive.google.com/drive/folders/1C-BP9-9_yfsV0AHtiIz-LM76FHoBTJh9?usp=sharing) [Docs from Docker.](https://docs.docker.com/get-started/docker-overview/)

---

</details>

Each model you submit will be built into a separate Docker image, which will be run together and communicate via their exposed network endpoints.

Most of the Docker setup is already done for you in the `til-ai/til-25` template repository. The existing `Dockerfile` is already functional; it sets up your image with the right base image and settings, installs your dependencies, copies your `src/` folder, and sets up your network endpoint. If you know what you're doing and wish to modify your `Dockerfile`, you're welcome to do so.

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

Here's an example. If you see something in your code like this, where you call `.from_pretrained()` using the name of a model ID from Hugging Face, this won't work upon submission, because it can't access [huggingface.co](https://huggingface.co).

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
tokenizer = AutoTokenizer.from_pretrained("distilbert-base-uncased")
model = AutoModel.from_pretrained("distilbert-base-uncased")
```

You can choose whichever filepath you like to save your model weights. However, we recommend naming the final folder `models/` because we've added this path to the template's `.gitignore`, which tells Git not to track it. You shouldn't commit large files like model weights, training data, and results to Git. You can, of course, choose whatever folder name you like and add it to `.gitignore` yourself.

---

</details>

You're now ready to build your Docker image. First, `cd` into the directory you want to build, such as `asr`, `ocr`, etc. Then, build the image using Docker with an image name and (optionally) an image tag. Your image name should follow the format `TEAM_ID-CHALLENGE`.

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

> [!TIP]
> Although it's not necessary for submission, you should `docker run` your image locally to test it before submitting for evaluation. You'll get a sample score and you can catch errors early on. We've written a [Local testing](Local-testing) guide.

## Submit your image

**Overview**: You submit your model for evaluation by pushing the Docker image built using the `til` command.

Submitting your model is easy, just use the `til` command in your Vertex AI Workbench. You'll need to pass in the name and tag of your Docker image; you can always look this up again by running `docker image ls`.

```Bash
til submit TEAM_ID-CHALLENGE:TAG
til submit TEAM_ID-CHALLENGE         # If you didn't tag it.
```

> [!NOTE]
> The `til` command is only available in your Vertex AI Workbench. It's not built into Bash or installable via tools like `apt` or `brew`. We strongly recommend that you submit your models from Vertex AI, but if you must, we explain how to do it manually for power users.

This will push your model to Google Artifact Registry and submit it for evaluation. You'll receive notifications on your team's private Discord channel when your model has been submitted, queued, and evaluated. If you achieve a new high score, it'll be updated in the [Leaderboard](https://www.notion.so/tribegroup/BrainHack-2024-TIL-AI-Guardian-s-Handbook-c5d4ec3c3bd04b0db0329884c220791f).

## Power users

The above steps are the best option for the vast majority of participants. While you can avoid `til submit` by running its constituent steps manually, there is almost never a reason to do so.

The one exception is if you prefer to train your models on your local machine, in which case your images will be built entirely locally, and you'll want to submit your model directly from there. If you're only using your local machine to write code, while your training still takes place on Vertex AI, you won't need to do this. Since this guide is for participants who are familiar with AI development, we'll gloss over some beginner-level details.

`til submit` runs three commands to submit your model:
* `docker tag` to tag your model image with the URI of your team's repository on Google Artifact Registry.
* `docker push` to push your image.
* `gcloud ai models upload` to upload your model to Google AI Platform for evaluation.

Your team's Google Artifact Registry repo URI follows the naming scheme `asia-southeast1-docker.pkg.dev/dsta-angelhack/repository-TEAM_ID`. This is what you'll tag your Docker image with, along with the image ref (`name:tag`).

Here are the flags you need to pass to `gcloud ai models upload`:
* `--region`: `asia-southeast1`
* `--display-name`: The name of your image.
* `--container-image-uri`: The full URI of your container image on Artifact Registry, including the image ref.
* `--container-health-route`: `/health`
* `--container-predict-route`: The prediction endpoint route in your model server. This is different for each model; check the `Dockerfile` for the correct value.
* `--container-ports`: The port on which your server is listening. This is different for each model; check the `Dockerfile` for the correct value.
* `--version-aliases`: `default`
