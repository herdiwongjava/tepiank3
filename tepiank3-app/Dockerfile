# File: tepiank3-app/Dockerfile

# --- Stage 1: Build React ---
FROM node:20-alpine as builder

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# PENTING: Set ENV saat build time agar Vite bisa membakarnya ke dalam code
# Kita set ke /api karena Nginx (satu domain) yang akan mem-proxy-kannya
ENV VITE_API_BASE_URL=/api
ENV VITE_NODE_ENV=production

RUN npm run build

# --- Stage 2: Serve dengan Nginx ---
FROM nginx:alpine

# Copy hasil build dari Stage 1 ke folder Nginx
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy konfigurasi custom Nginx kita
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]