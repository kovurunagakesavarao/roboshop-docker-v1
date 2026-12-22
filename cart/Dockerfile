FROM node:24.24.0-alpine3.25  
#24.24
WORKDIR /app
COPY server.js ./
COPY package.json ./
RUN npm install
# ENV REDIS_HOST="redis://redis:6379" \
#     CATALOGUE_HOST="catalogue" \
#     CATALOGUE_PORT="8080"
CMD ["node", "server.js"]    
