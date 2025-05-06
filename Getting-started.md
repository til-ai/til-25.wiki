# Getting started

Welcome, Guardian! This is your first-time setup guide. Follow the steps below to get your environment up and running.

## Prerequisites

You should already have access to your team's Vertex AI Workbench and your team's private channel in the TIL-AI Discord server.

You should know and memorize your **Team ID**. Your Team ID is a unique string that's used for identifying your images, buckets, workbench, results, and other resources. Your Team ID is the same as the name of your team's private Discord channel. This is different to your **Team Name**, which is the name your team used to sign up.

We strongly recommend that you have a [GitHub account](https://github.com), which will allow you to create your own copy of this repository.

## Open your Vertex AI Workbench

Head over to the [instance list](https://console.cloud.google.com/vertex-ai/workbench/instances?project=til-ai-2025). Make sure you're logged into the correct Google account.

Find the instance for your team (you can use the filter to search by your team ID). Click **Open JupyterLab** next to your instance name (**not** the instance name itself, which you don't have access to).

Your JupyterLab environment should open after your instance starts up, which may take a few minutes.

The icon to the left of your instance name indicates its status. A green tick means it's started and running, and a grey square means it's stopped. We recommend you manually stop your instance when no one in your team is using it; learn more at [Pro tips]() TK Link.

## Check out the template

**Overview**: You'll need to copy the files in the [`til-ai/til-25`](https://github.com/til-ai/til-25) to your Vertex AI Workbench so you can work on your project. You'll use our template to create your own private copy, and clone it into your environment.

**Only one member of your team needs to do this.**

Start by creating your own copy of this repo from the template. Head to [the homepage of this repo](https://github.com/til-ai/til-25) and click: **"Use this template"** → **"Create a new repository"**. Follow the instructions to create a repo in your own GitHub account.

> [!WARNING]
> Make sure your GitHub repo is **private**. Otherwise, anyone on the Internet can view your code (including your competitors!). If you like, you can [give your teammates access to your private repo](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-access-to-your-personal-repositories/inviting-collaborators-to-a-personal-repository).

> [!TIP]
> It's not strictly necessary to create your own copy of this template repo. If you know what you're doing, you can simply clone this repo into your Vertex AI Workbench, and work locally without pushing your commits to a remote, or even without source control at all. However, we don't recommend this, in case you accidentally brick your workbench and it needs to be reset.

<details>

<summary>To clone your private repo into your workbench, you'll need to authenticate to the Git client in your Vertex AI Workbench using a GitHub Personal Access Token (PAT). Expand this section to see how.</summary>

### Generating a GitHub personal access token

These steps need to be done by the person who owns your repo.

1. Go to [Personal access token settings](https://github.com/settings/personal-access-tokens) for your GitHub account.
   * You can also access this by heading to [github.com](https://github.com), logging in, clicking your profile picture in the top right corner, then **Settings** → **Developer settings** (in the left sidebar) → **Personal access tokens** → **Fine-grained tokens**.
2. Click **Generate new token**. You might need to sign in again. Follow the instructions to create a new token.
   * You can fill in any value for **Token name**.
   * Make sure your personal GitHub account is selected under **Resource owner**.
   * Choose an **Expiration**. After this date, your token will become invalid, so make sure it'll work for long enough to last you through the competition.
   * Under **Repository access**, select **Only select repositories**. Then, in the dropdown that appears, choose your copy of the `til-25` repo.
   * Under **Permissions**, expand the **Repository permissions** section. Find **Contents**, then select **Access: Read and write**. You don't need to change anything else.
     * With these settings, your token can only read and write the source code in your repo. You can change these permissions in the future, in case you'd like it to have other permissions.
   * Click **Generate token**, and confirm your selections.
3. On the page that follows, copy the newly generated token and save it somewhere securely. It looks like `github_pat_` followed by a long string of characters.
   * You'll only be shown your token once (immediately after you generate it). After this, GitHub will never show it to you again, so make sure you save it somewhere safe and secure.

> [!CAUTION]
> Treat your token like a password. Anyone who has a copy of your token will have access to the permissions you defined in Step 2.

Once you have your token, you can use it to authenticate the Git client in your Vertex AI Workbench.

1. Open your [Vertex AI Workbench on Google Cloud Platform](https://console.cloud.google.com/vertex-ai/workbench/instances?project=til-ai-2025).
2. Open a new terminal inside your workbench, and log into Git by running these commands.
   ```bash
   git config user.name "Your Name"
   git config user.email "Your email"
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
   ```
   * After this, you'll be asked to log in using your **username** and **password**. Your username is your GitHub username. Your password is the PAT you generated in Step 3. You should **not** use your account's actual password here, or anyone in your team can access anything in your GitHub account.
   * The repo URL you clone should be *your own* copy of the template, not the `til-ai/til-25` template itself.
   * It's best if the email you configure Git with is one of the emails in your GitHub account.

And now you're done! Your Vertex AI Workbench now contains all the files in your repo. You can commit, branch, and push to your heart's content.

> [!NOTE]
> The Vertex AI Workbench is shared with your team. That means logging into Git with one account will log it in for all other members, and if they make a commit, it'll show as being done by the one person who's logged in. If you want to avoid this, you can get each member of your team to generate their own PAT. Alternatively, see the [Power users](#for-power-users) section below.

[Read more about GitHub Personal Access Tokens.](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

---

</details>

> [!TIP]
> Git is a useful tool for tracking the history of your code and protecting against accidents. You can read some of our suggestions for using Git in [Pro tips]() TK Link.

## Set up your development environment

**Overview**: Now that your files are copied, we need to finish setting up the dependencies your code requires.

<details>

<summary><a href="https://realpython.com/python-virtual-environments-a-primer/">Python virtual environments</a> let you create separate environments for different parts of your project. Expand this section for a quick overview. </summary>

### Python virtual environments

Each virtual environment lives in a subdirectory at the top level of your project folder. With virtual environments, you can have different dependencies and even Python versions for different parts of your project. Each virtual environment essentially contains a fresh, independent installation of Python; you'll use the Python executable inside your virtual environment (not the global system installation) for running your files.

First, create a fresh virtual environment. In the example below, `env` is the name of your environment.

```bash
python -m venv env
```

You then need to activate your virtual environment, before you run any Python file or install any dependencies. If you don't activate it, installations and runs will continue to be from your system installation. The first part, `env` in this example, should match the name of your environment you created previously. You might need to do this with every new terminal you create.

```bash
source env/bin/activate
```

Once this is done, you should see something like `(env)` appear before your username in the terminal: `(env) yourname@yourhost`.

[More about Python virtual environments.](https://realpython.com/python-virtual-environments-a-primer/)

---

</details>

In your Vertex AI Workbench, create a new terminal, and run this:

```bash
# Creates a virtual environment called "env"
python -m venv env

# Activates the "env" environment. You might need to do this for every new terminal.
source env/bin/activate

# Installs all the dependencies in requirements-dev.txt.
pip install -r requirements-dev.txt
```

> [!TIP]
> Virtual environments isolate your dependencies. If different parts of your project need conflicting versions of libraries, you can create multiple virtual environments and switch between them. If you're doing this, make sure you check which environment is active before running or installing dependencies.

And now you're all set up, so get coding! You can take a look at [Pro tips]() to see some of our suggestions for supercharging your workflow, and [Building and submitting]() to see how to get your models submitted and evaluated. TK links

## For power users

This section isn't necessary to get your environment working. But, we know there are lots of power users amongst our Guardians who would like to use their own workflows for development. Since this section is for them, we'll assume a more experienced audience here.

If you're annoyed by having to repeatedly log in to Git, you can install the GitHub CLI, `gh`. Then, you can `gh auth login` once with your PAT, and your credentials will be persisted. However, do remember the earlier note about how your Vertex AI Workbench is shared between all your teammates. You can log out using `gh auth logout`.

If you'd like to stick to your favorite local dev tools like Visual Studio Code, you can [SSH into your JupyterLab instance](https://cloud.google.com/vertex-ai/docs/workbench/instances/ssh-access) in your Vertex AI Workbench. Most code editors have extensions that let you develop remotely via SSH; [here's one for VS Code](https://code.visualstudio.com/docs/remote/ssh).

Alternatively, a simpler but slightly more manual method is to clone the repo locally using Git, then push and pull between your local machine and the Vertex AI Workbench.

Even if you prefer to develop locally, we recommend against [submitting your images]() (TK LINK) for evaluation from your local machine. Run the command from either the Vertex AI web interface or via SSH. Your Vertex AI Workbench is already set up with the tools and permissions to run submission seamlessly. If you insist, you can configure your local `gcloud` to act as your team's service account, but we don't recommend it.
