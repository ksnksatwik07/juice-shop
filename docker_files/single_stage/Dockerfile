FROM node:24-bookworm-slim
WORKDIR  /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 https://github.com/juice-shop/juice-shop.git .

RUN npm ci
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
