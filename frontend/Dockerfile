# base image
FROM node:24-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .

# staging image
FROM base AS staging
RUN npm run build -- --mode staging
EXPOSE 4173
CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0"]

# production image
FROM base AS production
RUN npm run build -- --mode production
EXPOSE 4173
CMD ["npm", "run", "preview", "--", "--host", "0.0.0.0"]
