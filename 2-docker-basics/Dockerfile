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

# COMMANDS:

# docker build .  --> To build the image using Dockerfile in current directory
# docker build -t my-node-app .  --> To build the custom image with a name

# docker run -p 3000:80 image_id  --> To run the container from the image using image id
# docker run -p 80:80 my-node-app  --> To run the container from the custom image
# docker run -d -p 80:80 my-node-app  --> To run the container in detached mode

# docker attach container_id  --> To attach to a running container
# docker logs container_id  --> To see the logs of a running container
# docker logs -f container_id  --> To follow the logs of a running container

# docker start container_id  --> To start a stopped container
# docker start -a container_id  --> To start and attach to a stopped container

# docker ps  --> To see the running containers
# docker ps -a  --> To see all containers (running + stopped)

# docker stop container_id  --> To stop a running container
# docker rm container_id  --> To remove a stopped container

# docker rmi image_id  --> To remove an image
# docker rmi my-node-app  --> To remove a custom image

# docker images  --> To see all images
# docker system prune  --> To clean up unused images, containers, and networks

# NOTES: Images are built in layers, each instruction in the Dockerfile adds a new layer.