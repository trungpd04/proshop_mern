# ============================================================
# Backend Dockerfile
# Build context: proshop_mern/ (root)
# Cần root package.json vì "type":"module" và start script
# ============================================================
FROM node:16-alpine

WORKDIR /app

# Copy root package.json (chứa "type":"module" và dependencies backend)
COPY package.json package-lock.json ./

# Chỉ cài production dependencies (bỏ qua nodemon, concurrently)
RUN npm ci --only=production

# Copy backend source
COPY backend/ ./backend/

# Tạo thư mục uploads (multer cần)
RUN mkdir -p uploads

EXPOSE 5000

CMD ["node", "backend/server.js"]
