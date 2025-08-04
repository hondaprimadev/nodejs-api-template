
# ===================================================================
# Tahap 1: BUILDER - Instal semua dependensi & kompilasi kode
# ===================================================================
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install
COPY . .
RUN pnpm build

# ===================================================================
# Tahap 2: PRODUCTION - Image final yang ramping
# ===================================================================
FROM node:20-alpine
WORKDIR /app

# Salin package.json yang di-generate khusus untuk service ini
COPY ./deploys/users/package.json ./package.json

# Instal HANYA dependensi produksi berdasarkan package.json baru
RUN npm install -g pnpm && pnpm install --prod

# Salin hasil build dari tahap 'builder'
COPY --from=builder /app/dist ./dist

# Salin file .env.production
COPY ./deploys/users/.env.production ./.env

EXPOSE 2001
# Jalankan aplikasi menggunakan skrip start standar
CMD ["pnpm", "start"]
