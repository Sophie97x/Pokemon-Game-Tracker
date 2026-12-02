FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

ENV API_HOST=0.0.0.0
EXPOSE 5000

CMD ["npm", "run", "dev"]
