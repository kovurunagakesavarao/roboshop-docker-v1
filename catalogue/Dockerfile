FROM node:24.24.0-alpine3.25
#24.24
# USER roboshop
WORKDIR /app
COPY server.js ./
COPY package.json ./
RUN npm install 
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]   