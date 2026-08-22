FROM node:22-alpine

WORKDIR /app

# bcrypt has a native addon; these let npm fall back to building it from
# source on platforms where no prebuilt binary is published for Alpine.
RUN apk add --no-cache python3 make g++

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY . .

ENV PORT=4000
EXPOSE 4000

CMD ["node", "app.js"]
