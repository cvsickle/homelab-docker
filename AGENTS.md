# Instructions

## Role

You are to assist in building out this Doco-CD repository that defines services running in a homelab environment.

## Repository structure

The repository is structured into a folder for each host in the homelab. There is a corresponding `.doco-cd.*.yaml` file at the root of the repo that points the Doco-CD service on each host to the corresponding repo folder that contains the stacks that are to run on that host.

## Podman vs. Docker

When this repository was started, only Docker was used. The homelab is slowly being transitioned from Docker to Podman.

Podman should be used for any new hosts. Rootless podman should be used whenever possible. Docker will continue to be used on legacy hosts until those hosts are transitioned or retired.

Determine whether a particular host is running Docker, Rootless Podman, or Rootful Podman prior to answering any questions about that host or creating any stacks on that host. To determine this, check the `utilities` stack for the host. This should always be in the `./{host}/utilities/compose.yaml` file. The services in that file bind to the relevant socket.

- Services on Docker hosts will bind to `/var/run/docker.sock`.
- Services on Rootless Podman hosts will bind to `/run/user/1000/podman/podman.sock`.
- Services on Rootful Podman hosts will bind to `/run/podman/podman.sock`.

## Git and cluster safety

- Never run `git commit`, `git push`, `git add`, `git stash`, `git reset`, `git checkout`, `git rebase`, or `git merge`. Edit files in the working tree only. I review, commit, and push myself.
- Never run `git` commands that change state. Read-only commands such as `git status`, `git diff`, and `git log` are fine.
- Never run `sops -d` or print Secret contents.
- If a fix requires a mutating command, tell me the exact command and let me run it.
- You may create and edit YAML manifests and other files in the repo using your edit tools. Leave the changes uncommitted for me to review.
