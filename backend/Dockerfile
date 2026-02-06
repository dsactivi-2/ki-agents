# Agent Platform - Backend (deine eigenen AI Agents)
FROM node:20-alpine

WORKDIR /app

# Install dependencies for native modules
RUN apk add --no-cache python3 make g++

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code and agent profiles
COPY . .

# Expose ports (HTTP API + WebSocket)
EXPOSE 3001 3002

# Environment defaults
ENV NODE_ENV=production
ENV PORT=3001
ENV WS_PORT=3002

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3001/health || exit 1

# Start the server
CMD ["node", "src/index.js"]
