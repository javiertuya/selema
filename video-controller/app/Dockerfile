FROM node:24-alpine@sha256:0b019592717d952c939500c73f855a8441f7b6d0b9ad4b4cdcaf086c7de477c4

# Docker client to manage the recorder containers through the mounted docker socket.
# The static binary is copied from the official image, so that it does not depend on the packages of the base image
# (e.g. the docker.io package of Debian bookworm is too old for current docker daemons).
COPY --from=docker:29-cli@sha256:eade43d42d61395f3378ab33afb671f8f31cdc1429a525341911346348173c35 /usr/local/bin/docker /usr/local/bin/docker

WORKDIR /app

# Copy the lockfile explicitly: if it is missing the build fails instead of silently resolving a different tree
COPY package.json package-lock.json ./
COPY ./*.js ./
RUN mkdir data && npm ci --omit=dev

# The user is not set here: it is set at run time from docker-compose-controller.yml
# (CONTAINER_USER variable, root by default), because this service needs access to the mounted docker socket.
# To run under the standard node user, uncomment the two lines below and add to the compose service
# the gid of the host docker group, so that the non root user can still use the socket:
#   user: ${CONTAINER_USER:-node}
#   group_add:
#     - ${DOCKER_GID:?}
#RUN chown -R node:node ./
#USER node

EXPOSE 4449
CMD [ "node", "server.js" ]
