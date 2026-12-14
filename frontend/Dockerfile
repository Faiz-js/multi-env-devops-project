FROM node:24-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

ARG VITE_BACKEND_URL = ""

ENV VITE_BACKEND_URL=$VITE_BACKEND_URL

COPY . .

RUN npm run build -- --mode staging

EXPOSE 4173

CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0"]
