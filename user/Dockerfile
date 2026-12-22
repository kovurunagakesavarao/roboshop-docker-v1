FROM node:24.24.0-alpine3.25
#24.24
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install
ENV REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node", "server.js"]
    