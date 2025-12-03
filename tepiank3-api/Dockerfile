# File: tepiank3-api/Dockerfile

# Gunakan node versi LTS alpine agar ringan
FROM node:20-alpine

# Install OpenSSL (Wajib untuk Prisma di Alpine)
RUN apk add --no-cache openssl

WORKDIR /app

# Copy package.json dulu agar caching layer docker optimal
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy prisma schema
COPY prisma ./prisma/

# Generate Prisma Client
RUN npx prisma generate

# Copy sisa source code
COPY . .

# Expose port (hanya dokumentasi, mapping asli di docker-compose)
EXPOSE 3001

# Command default (Migrate dulu baru start server)
# Kita menggunakan shell script inline untuk production
CMD ["sh", "-c", "npx prisma migrate deploy && node server.js"]