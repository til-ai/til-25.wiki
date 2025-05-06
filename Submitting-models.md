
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
