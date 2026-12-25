---
title: "Running my own GitLab with Docker"
date: 2026-12-24
lang: en
translation_key: gitlab-docker-compose
---

## What’s in docker-compose.yml

Here’s my Compose file after upgrading to GitLab Community Edition 19.7.0. It defines one service and three named volumes.

```yaml
services:
  web:
    image: 'gitlab/gitlab-ce:19.7.0-ce.0'
    container_name: gitlab
    restart: always
    ports:
      - '80:80'
      - '443:443'
      - '22:22'
    volumes:
      - 'gitlab_config:/etc/gitlab'
      - 'gitlab_logs:/var/log/gitlab'
      - 'gitlab_data:/var/opt/gitlab'
    shm_size: '2gb'

volumes:
  gitlab_config: {}
  gitlab_logs: {}
  gitlab_data: {}
```

| Setting | What it does |
| --- | --- |
| `services` → `web` | Declares a service named `web`. I use that name in Compose commands such as `docker compose logs web`. |
| `image: 'gitlab/gitlab-ce:19.7.0-ce.0'` | Selects the official Community Edition image and pins the exact tag. I can see which release Compose will request the next time it runs. |
| `container_name: gitlab` | Names the container `gitlab`, so I can read its logs with `docker logs gitlab`. |
| `restart: always` | Docker starts the container again after a crash or when Docker restarts. If I stop the container manually, it stays stopped until I start it again or restart Docker. |
| `ports` | In each pair, the host port is on the left and the container port is on the right. `80:80` publishes HTTP, `443:443` publishes the port for HTTPS, and `22:22` publishes SSH for Git. HTTPS also requires TLS configuration in GitLab. With no host IP specified, Docker publishes these ports on all host interfaces by default. |
| `shm_size: '2gb'` | Sets a 2 GiB limit for shared memory at `/dev/shm`. The container’s overall memory limit is a separate setting. |

The file uses `volumes` in two places. Under `web`, each entry mounts a named volume at a directory inside the container. The top-level block at the end declares the volumes, and `{}` keeps the defaults. [Docker Compose volume reference](https://docs.docker.com/reference/compose-file/volumes/)

| Volume | Mount point | What GitLab stores there |
| --- | --- | --- |
| `gitlab_config` | `/etc/gitlab` | Instance configuration and secrets. You also need these when restoring a backup. |
| `gitlab_logs` | `/var/log/gitlab` | Logs from GitLab’s services. |
| `gitlab_data` | `/var/opt/gitlab` | Application data, including the PostgreSQL database and Git repositories in my installation. |

## How to start and check GitLab

I run these commands from the directory containing `docker-compose.yml`.

| Command | Why I run it |
| --- | --- |
| `docker compose ps` | Shows the state and published ports of containers in this Compose project. To check whether another container already uses the name from my file, I use `docker ps -a`. |
| `docker compose up -d` | Starts the service in the background. On the first run, Compose pulls the image if needed and creates the container. |

### Signing in for the first time and changing the password

After running `docker compose up -d`, open `http://localhost/users/sign_in` on the computer running Docker. My file maps `80:80`, so you can leave the port number out of the URL. On the first run, GitLab can take a few minutes to show the sign-in form.

Sign in as `root`. GitLab writes the initial password to `/etc/gitlab/initial_root_password` inside the container. Run the following command from the directory containing `docker-compose.yml` and copy the value after `Password:`.

```powershell
docker compose exec -T web grep 'Password:' /etc/gitlab/initial_root_password
```

Change the password in your account settings as soon as you sign in.
