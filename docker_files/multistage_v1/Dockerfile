FROM node:24-bookworm-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    ca-certificates \
    && update-ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --depth 1 https://github.com/juice-shop/juice-shop.git .

RUN npm ci && npm run build

FROM node:24-bookworm-slim AS runtime
WORKDIR /app
COPY --from=builder /app  /app/.
EXPOSE 3000
CMD ["npm", "start"]
