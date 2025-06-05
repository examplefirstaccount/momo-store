FROM node:16-alpine AS builder
WORKDIR /app
COPY . .
RUN npm install && npm run build && npm cache clean --force

FROM nginx:1.28-alpine-slim
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80