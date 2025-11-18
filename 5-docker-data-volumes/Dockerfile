FROM node:18-alpine

WORKDIR /app

COPY package*.json /app

RUN npm install

ARG DEFAULT_PORT=80

COPY . .

ENV PORT=$DEFAULT_PORT

EXPOSE $PORT

# VOLUMES --> Used to persist data or share data between containers, even if container is removed.
# VOLUME [ "/app/feedback" ] --> This creates an anonymous volume at /app/feedback in the container.

CMD ["npm", "start"]



# ===============================================================
# DOCKER VOLUMES — BASIC TO ADVANCED
# ===============================================================


# ---------------------------------------------------------------
# BASIC: Types of Volumes
# ---------------------------------------------------------------
# 1️ amed Volumes  → Explicitly created and reusable.
# 2️ Anonymous Volumes → Automatically created when you use VOLUME in Dockerfile without a name.
#
# Named volumes persist beyond container removal.
# Anonymous volumes are removed when the container is removed (if --rm is used).


# ---------------------------------------------------------------
# BASIC COMMANDS
# ---------------------------------------------------------------
# docker volume ls                              --> List all volumes
# docker volume create <volume_name>            --> Create a named volume
# docker volume inspect <volume_name>           --> View details of a specific volume
# docker volume rm <volume_name>                --> Remove a named volume
# docker volume prune                           --> Remove all unused (dangling) volumes


# ---------------------------------------------------------------
# INTERMEDIATE: Using Named Volumes in Containers
# ---------------------------------------------------------------
# docker run -d -p 3000:80 --rm --name feedback-app \
#     -v <volume_name>:<container_path> <image_name>
# --> Run a container with a named volume

# Example:
# docker run -d -p 3000:80 --rm --name feedback-app \
#     -v feedback-data:/app/feedback feedback-node


# ---------------------------------------------------------------
# INTERMEDIATE: BIND MOUNTS
# ---------------------------------------------------------------
# Bind mounts directly link a host folder container folder.
# Useful for live code updates during development.

# docker run -d -p 3000:80 --rm --name <container_name> \
#     -v <volume_name>:<container_path_for_data> \
#     -v "absolute_path_on_host:container_path" <image_name>:<image_tag>

# Example:
# docker run -d -p 3000:80 --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app" feedback-node
# --> Here, node_modules won’t exist inside the container if not present on host.


# ---------------------------------------------------------------
# ADVANCED: Combining Volumes + Excluding node_modules
# ---------------------------------------------------------------
# docker run -d -p 3000:80 --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app" \
#     -v /app/node_modules feedback-node
#
# → Creates:
#   - Named volume for persistent feedback data
#   - Bind mount for live app folder
#   - Anonymous volume for node_modules (excluded from override)

# NOTE:
# If a path overlaps between a bind mount and a volume,
# the VOLUME (named or anonymous) takes precedence and won’t be overridden.


# ---------------------------------------------------------------
# SHORTCUTS FOR HOST PATHS
# ---------------------------------------------------------------
# macOS / Linux:  -v $(pwd):/app
# Windows:        -v "%cd%":/app


# ---------------------------------------------------------------
# ADVANCED: READ-ONLY BIND MOUNTS
# ---------------------------------------------------------------
# Add :ro at the end to make bind mounts read-only (default is read-write)

# Example:
# docker run -d -p 3000:80 --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app:ro" \
#     -v /app/node_modules feedback-node


# ---------------------------------------------------------------
# ADVANCED: Using Environment Variables
# ---------------------------------------------------------------
# Option 1 — Inline variables:
# docker run -d -p 3000:8000 \
#     -e PORT=8000 -e AUTH_SECRET=mySecret \
#     --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app:ro" \
#     -v /app/temp -v /app/node_modules feedback-node

# Option 2 — Using .env file:
# docker run -d -p 3000:8000 \
#     --env-file ./.env \
#     --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app:ro" \
#     -v /app/temp -v /app/node_modules feedback-node

# ---------------------------------------------------------------
# ADVANCED: Combining Build Args + Env Variables
# ---------------------------------------------------------------
# docker build -t feedback-node --build-arg DEFAULT_PORT=8000 .
# docker run -d -p 3000:8000 \
#     --env-file ./.env \
#     --rm --name feedback-app \
#     -v feedback-data:/app/feedback \
#     -v "/Users/sujitmali/Desktop/Docker/5-docker-data-volumes:/app:ro" \
#     -v /app/temp -v /app/node_modules feedback-node

# ---------------------------------------------------------------
# SUMMARY
# ---------------------------------------------------------------
# NAMED VOLUMES → Persistent data across container recreations.
# ANONYMOUS VOLUMES → Temporary, removed with container (--rm).
# BIND MOUNTS → Live code sync between host and container.
# docker volume prune → Regularly clean up unused volumes.

# ===============================================================
