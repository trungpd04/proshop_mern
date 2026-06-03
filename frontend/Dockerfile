# ============================================================
# Frontend Dockerfile — Multi-stage build
# Stage 1: Build React app
# Stage 2: Serve static files via nginx (nhẹ hơn node:serve)
# ============================================================

# --- Stage 1: Build ---
FROM node:16-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./

# Cài đủ deps (bao gồm react-scripts)
RUN npm ci

COPY . .

# Build production bundle → /app/build/
RUN npm run build

# --- Stage 2: Serve ---
FROM nginx:1.25-alpine

# Copy build output từ stage 1
COPY --from=builder /app/build /usr/share/nginx/html

# Config nginx xử lý React Router (SPA — catch-all về index.html)
COPY nginx-spa.conf /etc/nginx/conf.d/default.conf

EXPOSE 3000

CMD ["nginx", "-g", "daemon off;"]
