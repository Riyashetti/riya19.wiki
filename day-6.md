**_GITHUB COMMANDS_**


**_1**. Initializes a new Git repository in your local folder. Run this inside the folder that_
_contains your webpage._

**_git init_**

**_2.** Sets your Git identity. Required once per machine._
_git config --global user.name "Your Name"_
_git config --global user.email "you@example.com"_

**_3.** Adds all modified/created files to the staging area (prepares them to be committed)._
_git add ._

**_4**. Commits the changes with a message (a snapshot of your current work)_
_git commit -m "Your commit message"_

**_5.** Links your local repo to GitHub remote repo. Replace with your actual repo URL._
_git remote add origin https://github.com/yourusername/your-repo.git_

**_6.** Verifies the connected remote repository._
_git remote -v_

**_7. **Pushes your local code to GitHub’s main branch for the first time (the -u links your_
_local and remote branch)._
_git push -u origin main_

**_8.** Pushes changes after the initial -u is set._
_git push_

**_9.** Pulls the latest code from GitHub into your local project. Resolves if others have_
_updated the repo._
_git pull_

**_10.** Downloads a GitHub repo to your local system._
_git clone https://github.com/username/repo.git_

**_11.** Shows the status of your files (tracked, modified, untracked)._
_git status_

**_12.** Shows commit history._
_git log_

**_13.** Shows the changes between commits or your working directory and the last commit._
_git diff_

**_14.** Lists all branches and highlights the current one._
_git branch_

**_15.** Creates a new branch._
_git branch branch_name_

**_16.** Switches to another branch._
_git checkout branch_name_

**_17.** Merges another branch into your current branch._
_git merge branch_name_

**_18.** Discards changes in the working directory (uncommitted)._
_git restore filename_

**_19.** Unstages a file (removes it from staging area)_
_git reset HEAD filename_

**_20.** Resets the entire project to the last commit (DANGEROUS!)._

**__Example Flow to Upload Your Webpage to GitHub__**
_cd your-project-folder_

_git init_
_git add ._
_git commit -m "Initial commit"_
_git remote add origin https://github.com/username/repo-name.git_
_git branch -M main_
_git push -u origin main_

_GitHub Container Registry (GHCR) using GitHub_

**_Actions_**

_Docker file:_
_FROM python:3.9-slim_
_WORKDIR /app_
_COPY requirements.txt ._
_RUN pip install -r requirements.txt_
_COPY . ._
_EXPOSE 5000_
_CMD ["python", "app.py"]_
_git reset --hard_

**_21.** Temporarily saves your work and resets working directory._
_git stash_

_**22.** Restores the saved stash._
_git stash pop_

**_23.** Tags a version release (useful in production)._
_git tag v1.0_
_app.py_
_from flask import Flask, jsonify_
_import datetime_
_import random_
_app = Flask(name)_
_@app.route("/")_
_def home():_
_return "_

**_🚀DevOps Dashboard API_**
_Try /status to see CI/CD pipeline info._
_@app.route("/status")_
_def status():_
_stages = ["Build", "Test", "Deploy"]_
_results = ["Success", "Failed", "Running", "Queued"]_
_if name == "main":_
_app.run(host="0.0.0.0", port=5000)_
_requirements.txt_
_Flask==2.3.2_
_.github/workflows/docker-buid.yml_
_pipeline_data = {_
 _"pipeline_id": random.randint(1000, 9999),_
 _"project": "DevOps-Demo",_
 _"status": random.choice(results),_
 _"last_run": datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),_
 _"stages": {_
 _stage: random.choice(results) for stage in stages_
 _}_
_}_
_return jsonify(pipeline_data)_
_name: Docker CI/CD_
_on:_
_push:_
_branches: [main] # Triggers when pushing to the main branch_
_jobs:_
_build-and-push:_
_runs-on: ubuntu-latest_
_Save Docker name and password in Secrets_
_Secret Name Value_
_DOCKER_USERNAME uname_
_DOCKER_PASSWORD (your Docker password or token)_

**_steps:_**
_- name: Checkout source code_
 _uses: actions/checkout@v3_
_- name: Set up Docker Buildx_
 _uses: docker/setup-buildx-action@v3_
_- name: Log in to Docker Hub_
 _uses: docker/login-action@v3_
 _with:_
 _username: ${{ secrets.DOCKER_USERNAME }} # -> tenet00_
 _password: ${{ secrets.DOCKER_PASSWORD }} # -> DOCKER?/TENET^NOTREALLY (as_
_secret)_
_- name: Build and push Docker image_
 _uses: docker/build-push-action@v5_
 _with:_
 _context: ._
 _push: true_
 _tags: tenet00/testforactions:latest_

**_Hosting :_**
_https://railway.app_
_https://render.com_