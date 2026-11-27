FROM node:lts-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
# Copie du reste du code du serveur
COPY . .
ENV MONGO_URI=mongodb://mongodb:27017/mern-db
EXPOSE 9000
CMD ["npm", "start"]