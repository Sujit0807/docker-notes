# Use official Node.js image as base image
FROM node:18-alpine

# set working directory --> all commands will run in /app
WORKDIR /app

# copy package.json and package-lock.json to the container
COPY package*.json /app

# RUN --> during build time (docker build)
RUN npm install 

# copy all files to the container --> from host to container root directory
COPY . /app

# EXPOSE --> expose port to the host machine
EXPOSE 80

# CMD --> during run time --> starting container
CMD ["node", "server.js"]

# NOTE: docker images are immutable(read only), once built cannot be changed.

##############################################
# BASIC DOCKER COMMANDS
##############################################

# docker login  --> Log in to Docker Hub
# docker logout  --> Log out from Docker Hub

# docker ps  --> Shows all running containers
# docker ps -a  --> Shows all containers (running + stopped)
# docker images  --> Lists all Docker images available locally

# docker stop <container_id>  --> Stops a running container
# docker rm <container_id>  --> Removes a stopped container
# docker rmi <image_id>  --> Removes an image by its ID
# docker rmi my-node-app  --> Removes a custom-named image


##############################################
# IMAGE BUILDING
##############################################

# docker build .  --> Builds an image using the Dockerfile in the current directory
# docker build -t my-node-app .  --> Builds a custom image with the name "my-node-app"
# docker build -t my-node-app:1.0 .  --> Builds a custom image with name "my-node-app" and tag "1.0"

# docker tag <image_id or prev_image_name> <your_new_custom_image_name>:<your_custom_tag>  --> Tags an existing image with a new name and tag

# NOTE: while pushing to Docker Hub, the image name should be in the format: <dockerhub_username>/<image_name>:<tag>

##############################################
# RUNNING CONTAINERS
##############################################

# docker run -p 3000:80 <image_id>  --> Runs a container and maps port 3000 (host) to 80 (container)
# docker run -p 80:80 my-node-app  --> Runs a container from a custom image with port mapping
# docker run -d -p 80:80 my-node-app  --> Runs a container in detached (background) mode
# docker run -d -p 3000:80 --rm <image_id>  --> Runs a container in detached mode and auto-removes it after stopping
# docker run -d -p 3000:80 --name <your_custom_name> <image_id>  --> Runs a container with a custom name
# docker run -d -p 3000:80 --rm --name <your_custom_name> <image_id>:<tagName>  --> Runs a container with a custom name:tag and auto-removes it after stopping

##############################################
# COPY FILES BETWEEN HOST & CONTAINER
##############################################

# docker cp ./config.json <container_id>:/app/config.json  --> Copies a file from host to container

# docker cp <container_id>:/app/logs.txt ./logs.txt  --> Copies a file from container to host


##############################################
# CONTAINER MANAGEMENT
##############################################

# docker attach <container_id>  --> Attaches your terminal to a running container
# docker logs <container_id>  --> Shows logs of a running container
# docker logs -f <container_id>  --> Streams logs (follow mode)

# docker start <container_id>  --> Starts a stopped container
# docker start -a <container_id>  --> Starts and attaches to a stopped container


##############################################
# CLEANUP & MAINTENANCE
##############################################

# docker image prune  --> Removes all unused (dangling) images
# docker system prune  --> Cleans up unused images, containers, and networks


##############################################
# INSPECT IMAGES & CONTAINERS
##############################################

# docker inspect <image_id>  --> Shows detailed information about an image
# docker inspect <container_id>  --> Shows detailed information about a container


##############################################
# NOTES
##############################################

# Images are built in layers — each instruction in a Dockerfile creates a new layer.
# Containers are running instances of images.
# Use --rm to automatically delete the container after it stops.
# Use -d to run a container in detached (background) mode.
