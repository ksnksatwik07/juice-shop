# ==========================================
# Stage 1: Build the Juice Shop application
# ==========================================
FROM node:24-bookworm-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    ca-certificates \
    && update-ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --depth 1 https://github.com/juice-shop/juice-shop.git . \
    && rm -rf .git

RUN npm ci \
    && npm run build \
    && npm prune --omit=dev

# ==========================================
# Stage 2: Production image
# ==========================================
FROM node:24-bookworm-slim AS production

ENV NODE_ENV=production

WORKDIR /app

# Copy application metadata and required files
COPY --from=builder --chown=node:node /app/package.json ./
COPY --from=builder --chown=node:node /app/server.ts ./
COPY --from=builder --chown=node:node /app/ctf.key ./
COPY --from=builder --chown=node:node /app/swagger.yml ./

# Copy application files and production dependencies
COPY --from=builder --chown=node:node /app/.well-known ./.well-known
COPY --from=builder --chown=node:node /app/build ./build
COPY --from=builder --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/config ./config
COPY --from=builder --chown=node:node /app/data ./data
COPY --from=builder --chown=node:node /app/encryptionkeys ./encryptionkeys
COPY --from=builder --chown=node:node /app/frontend/dist ./frontend/dist
COPY --from=builder --chown=node:node /app/ftp ./ftp
COPY --from=builder --chown=node:node /app/i18n ./i18n
COPY --from=builder --chown=node:node /app/lib ./lib
COPY --from=builder --chown=node:node /app/models ./models
COPY --from=builder --chown=node:node /app/routes ./routes
COPY --from=builder --chown=node:node /app/views ./views

# Create writable runtime directories and assign ownership
RUN mkdir -p \
    /app/logs \
    /app/uploads/complaints \
    && chown -R node:node \
    /app/logs \
    /app/uploads \
    && chmod -R u+rwX \
    /app/logs \
    /app/uploads

USER node

EXPOSE 3000

CMD ["npm", "start"]
