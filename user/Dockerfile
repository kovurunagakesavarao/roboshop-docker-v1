FROM node:24.24.0-alpine3.25 as builder
WORKDIR /app
COPY package.json server.js ./
RUN npm install

FROM node:24.24.0-alpine3.25
WORKDIR /app
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
user roboshop    
COPY --from=builder /app /app
EXPOSE 8080
CMD ["node", "server.js"]



# FROM node:24.24
# WORKDIR /app
# COPY package.json ./
# COPY server.js ./
# RUN npm install
# ENV REDIS_URL="redis://redis:6379" \
#     MONGO_URL="mongodb://mongodb:27017/users"
# CMD ["node", "server.js"]
    