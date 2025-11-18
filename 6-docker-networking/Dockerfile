FROM node

WORKDIR /app

COPY package.json .

RUN npm install

COPY . .

CMD ["node", "app.js"]

# ---------------------------------------------------------------
# DOCKER NETWORK & CONTAINER CONNECTION COMMANDS
# ---------------------------------------------------------------

# ---------------------------------------------------------------
# CONNECTING TO LOCALHOST SERVER
# ---------------------------------------------------------------
# To connect with the localhost server from inside a Docker container:
# → Use 'host.docker.internal' instead of 'localhost' in your application code.

# ---------------------------------------------------------------
# CONNECTING CONTAINER TO CONTAINER (MANUAL METHOD)
# ---------------------------------------------------------------
# To connect one container (e.g. Node app) to another (e.g. MongoDB):
# 1. Inspect the target container to find its internal IP address:
#    docker container inspect <container_id>
# 2. Under the "Networks" section, find the "IPAddress".
# 3. Use that IP address in your application code to connect to the other container.

# ---------------------------------------------------------------
# CONNECTING CONTAINER TO CONTAINER (USING DOCKER NETWORK)
# ---------------------------------------------------------------
# Easier and recommended way: use Docker networks.

# Create a custom network
# docker network create <network_name>
# e.g. docker network create mynetwork

# Run containers on the same network
# docker run -d --name <container_name> --network <network_name> <image_name>

# Example:
# docker network create favourite-network
# docker run -d --name my-mongo --network favourite-network mongo
# docker run -d -p 3000:3000 --name my-node-app --network favourite-network my-node-mongo
