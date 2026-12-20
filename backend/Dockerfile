FROM node:24-alpine

ARG ENVIRONMENT

ENV NODE_ENV=$ENVIRONMENT

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]

EXPOSE 5000
