# srv-redis

Docker Compose setup to run a password-protected Redis on a remote Ubuntu server.

- For anyone who wants a small Redis container on their own server.
- Uses Docker Compose, Make and [humble-cli](https://github.com/marcopeg/humble-cli) (a Docker Compose wrapper).
- Runs the `redis:5.0.5` image.

Status: old (2019), not maintained. Versions and install steps are out of date.

## Quick start

1. Prepare the server: Docker, Docker Compose, humble-cli and Make. See [docs/server-setup.md](docs/server-setup.md).
2. Clone the repo:
   ```
   git clone https://github.com/alialfredji/srv-redis.git
   cd srv-redis
   ```
3. Create `.env.local` and set `REDIS_PASSWORD` (see the commented lines in `.env`).
4. Start Redis:
   ```
   make start
   ```

## Usage

- `make start`: (re)create the Redis container and follow its logs.
- `make stop`: stop and remove the containers.

## Docs

- [docs/server-setup.md](docs/server-setup.md): install Docker and the other tools on Ubuntu.
