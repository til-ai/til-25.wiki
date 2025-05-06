Here are some ideas for supercharging your workflow, contributed by TIL-AI alumni.

You can, of course, choose which of these suggestions to take on, and we encourage you to explore alternatives that better fit your needs. This isn't meant to be a step-by-step tutorial, so get your hands dirty and try things out!

**Contents**
- [Using Vertex AI](#using-vertex-ai)
- [Track history and prevent accidents with Git](#track-history-and-prevent-accidents-with-git)
- [Back up important checkpoints and model weights](#back-up-important-checkpoints-and-model-weights)
- [Submissions](#submissions)

## Using Vertex AI

The Vertex AI Workbench is a full GPU-equipped JupyterLab environment, which behaves as you'd expect a typical Python + Jupyter environment to. It's an entire virtual machine you can access on the fly.

You can start and stop your notebook instance from the [Google Cloud Platform UI](https://console.cloud.google.com/vertex-ai/workbench/instances?project=dsta-angelhack). Though instances will automatically shut down after 30 minutes of inactivity, it is preferred that you shut it down yourself after you are done, to reduce the costs associated with your compute and reduce the risk of accidentally corrupting your instance.

Vertex AI instances have been known to break in the past, which sometimes required resetting. To make sure you don't lose valuable work, we strongly recommend you back up your code and important model weights &mdash; we've outlined a few suggestions here.

## Track history and prevent accidents with Git

Git is a version control tool. It helps you track changes to your code, collaborate with teammates, and roll back if something breaks. Think of it as a time machine for your code. With Git, you can commit, push and pull code to a remote (such as GitHub), branch your repo, and more.

The JupyterLab interface comes with a built-in Git UI, which makes basic usage very simple. We recommend you regularly commit your code and push them to your remote on GitHub. If anything goes wrong, your code is easily recoverable. Git also makes it easy to test different solutions (through branching) and roll back to old versions (such as by tagging or checking out old commits).

> [!WARNING]
> Do not use Git to track or back up large files like model weights, checkpoints, or test data. These files should be added to your `.gitignore`. Otherwise, they will quickly cause your workspace to balloon in size, slow down your pulls and pushes, and your GitHub repo to exceed usage limits. Use cloud storage services like Google Cloud Storage to back up large files instead.

## Back up important checkpoints and model weights

todo

## Submissions

Before you submit, especially for the first time, make sure you [test your image locally](Local-testing) to make sure it's working, and get a rough idea of the score. It might take quite a while to get your results back after submitting &mdash; you don't want to find out, after a long wait, that all your cases errored out because of a silly mistake like forgetting to import a package. Local testing happens in your Vertex AI Workbench, so you can see full error logs and which exact test cases failed, which you can't do for submitted models.

Submit early. Don't put it off all the way until just before the deadline. The submission time is based on when your model is pushed to Artifact Registry and received by our server. As the deadline approaches, many teams submit models in the dying minutes, which can lead to network congestion and rate limiting. If your model doesn't arrive on time, it won't be counted.

> [!TIP]
> Changes have been made to the leaderboard in 2025. Instead of showing your *last* result, it now shows your *best* result. If two teams have the same result, the submission time is now used as a tie-breaker, with the earlier high-scoring submission ranking higher.
