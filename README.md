# hello-lab

A service on the Talos lab - hello-lab

Created from the Talos lab golden path.

- **Build:** every push to `main` builds `ghcr.io/amineer/hello-lab:<sha>` (GitHub Actions).
- **Deploy:** the workflow writes the new tag into `deploy/kustomization.yaml`; Argo CD syncs it.
- **URL:** https://hello-lab.lab.internal
- **First deploy:** merge the PR the template opened in `proxmox-talos-lab`.
- If the pod sits in `ImagePullBackOff`, make the GHCR package public (package settings).
