# Cloud Computing HW2 — Containers & CI/CD

- **Student:** Mohammad Javad Akbari (40231005)
- **Repository:** https://github.com/Javad-Ak/cloud-computing-hw2
- **GitHub Pages:** https://javad-ak.github.io/cloud-computing-hw2/
- **GHCR Packages:**
  - `ghcr.io/javad-ak/cc-hello:slim`
  - `ghcr.io/javad-ak/lab-queue:latest`

---

## Repository Structure

- `part1/` — Docker basics, `full` vs `slim` images, layer caching, and BuildKit secrets (`part1/secrets/`)
- `part2/` — Lab Queue HTTP service (file-backed with `fcntl.flock` + `os.replace`, plus Redis & Prometheus bonus stack), Nginx proxy, tests, and static Pages site
- `.github/workflows/ci.yml` — CI/CD pipeline (`lint`, `test`, `build`, `push`, `pages`, `tag`)
- `.github/workflows/deploy.yml` — Manual rollback of any Git tag to GitHub Pages

See [demo.md](demo.md) for the presentation-day walkthrough.
