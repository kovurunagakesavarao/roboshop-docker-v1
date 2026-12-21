FROM node:24.24
USER roboshop
WORKDIR /app
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/catalogue-v4.zip
RUN npm install 
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]   