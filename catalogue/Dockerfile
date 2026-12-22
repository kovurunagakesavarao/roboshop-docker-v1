FROM node:24.24.0-alpine3.25 as builder
WORKDIR /app
COPY server.js package.json ./
RUN npm install 


FROM node:24.24.0-alpine3.25
WORKDIR /app
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
CMD ["node", "server.js"]   



# FROM node:24.24.0-alpine3.25
# WORKDIR /app
# COPY server.js ./
# COPY package.json ./
# RUN npm install 
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]   