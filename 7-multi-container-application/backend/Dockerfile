FROM node:18-alpine

WORKDIR /app

COPY package*.json /app/

RUN npm install

COPY . .

ENV MONGODB_USERNAME=root
ENV MONGODB_PASSWORD=secret

EXPOSE 80

CMD ["node", "app.js"]