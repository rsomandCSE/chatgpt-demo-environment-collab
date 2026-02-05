# Nexus Repository Manager (Podman Compose)

Runs Sonatype Nexus Repository Manager 3 locally via Podman Compose, with persistent storage in `./nexus-data` (this repo lives on your Desktop).

## Prereqs (macOS)

- Podman installed
- A running Podman VM:
  - `podman machine init` (first time)
  - `podman machine start`

## Start

From this folder:

- `mkdir -p nexus-data`
- `podman-compose up -d`

Then open:

- `http://localhost:8081`

## Admin password

After the first start:

- `podman exec -it nexus cat /nexus-data/admin.password`

## Stop

- `podman-compose down`

## Notes

- The compose file uses the `latest` image tag; for reproducibility, pin to a specific version (or digest).
