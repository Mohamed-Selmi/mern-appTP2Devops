FROM node:lts-alpine
WORKDIR /app
COPY package*.json .
RUN npm install ./
COPY . .
EXPOSE 9000
ARG MONGO_URI=mongodb://mongodb:27017/todos
CMD ["npm","start"]