# ERPNext App Docker Image CI/CD

In this setup we will use CI/CD from GitLab and our ERPNext custom app will host on GitHub

You can use config in [production_setup/custom_app_gitlab](https://github.com/pipech/erpnext-docker-debian/tree/master/production_setup/custom_app_gitlab) as a starting point

There'll be 4 main step

1. Create GitLab repository placing file inside [production_setup/custom_app_gitlab](https://github.com/pipech/erpnext-docker-debian/tree/master/production_setup/custom_app_gitlab) to root of repository
1. Connect GitHub to GitLab & Config GitLab CI/CD environment
1. On server sign-in with GitLab and Docker credential
1. Install setup ERPNext site & secure database

For more detail on [GitLab CI/CD using Docker](https://docs.gitlab.com/ee/ci/docker/using_docker_build.html)

## Connect GitHub to GitLab & Config GitLab CI/CD environment

### 1. [Gen SSH Key](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-openssh/)

1. Run `ssh-keygen -t rsa -b 4096 -C "GITHUB_EMAIL"`
    - GITHUB_EMAIL: Your Github Email
2. It'll create `id_rsa` and `id_rsa.pub` in `.ssh` folder

### 2. [Create Github Deploy Keys](https://developer.github.com/v3/guides/managing-deploy-keys/#deploy-keys)

1. Open App Repository
2. Settings > Deploy keys > Add Deploy keys
3. Copy contect from `id_rsa.pub` into Key field

### 3. [Create Gitlab CI/CD Variables](https://gitlab.com/help/ci/variables/README#custom-environment-variables)

1. Open Deployment Repository
1. Settings > CI/CD > Variables
1. Add Variable
    - Type: File
    - Key: [`GITHUB_REPO`] - It's important to use this Key (Name) since it'll be reference in .gitlab-ci.yml
    - Value: Copy from `id_rsa` - "-----BEGIN RSA PRIVATE KEY-----..."
    - Protected: True
    - Mask: False
1. Save variables
1. Make sure that your working branch is Protected Branches or else variable won't be available in CI/CD [Settings > Repository > Protected Branches]

### 4. Config Dockerfile

1. Chage base image tag (If needed)
2. Change App URL

### 5. Triggered GitLab Pipeline

1. Open Deployment Repository
2. CI/CD > Pipelines > Run Pipeline

## On server sign-in with GitLab and Docker credential

### 1. Create Gitlab Deploy Token

1. Open Deployment Repository
2. Setting > Repository > Deploy Token
3. Add Deploy Token (or one token with both scopes)
    1. Name: `Image Token` [Will use to pull docker image]
        - Scopes
            - read_repository: `False`
            - read_registry: `True`
    2. Name: `Clone Token` [Will use to clone git repository]
        - Scopes
            - read_repository: `True`
            - read_registry: `False`
4. Copy username and token (Save it somewhere)

### 2. Pulling image into Server

1. `docker login -u USER -p PASS REGISTRY`
    - USER: Gitlab Deploy Token from step above
    - PASS: Gitlab Deploy Token from step above
    - REGISTRY:
        - Open Deployment Repository
        - Packages > Container Registry
        - Copy registry url
2. `docker pull REGISTRY:TAG`

### 3. Clone Gitlab repository into Server

1. `git config --global credential.helper store`
2. `git clone https://git_repo_url`
3. Fill-in `Clone Token` Usename & Password when prompted

## Config Stack
Use [instruction from pipech/erpnext-docker-debian](https://github.com/pipech/erpnext-docker-debian/wiki/Production-Setup)

- After deploy db stack run `/usr/bin/mysql_secure_installation` inside db container and complete all questionnaire

    - Do not `Disallow root login remotely` (Answer this question with `yes`)

- Don't forget to run `init.sql` in database container

- To start frappe container at first start, comment-out `bench clear-cache` and `bench build` command in `entrypoint_prd.sh`

- Then run command inside `init.sh` in frappe container line by line
