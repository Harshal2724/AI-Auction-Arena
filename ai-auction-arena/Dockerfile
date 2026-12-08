# Build the React frontend, then package it with the FastAPI application.
FROM node:22-alpine AS frontend-build
WORKDIR /frontend
COPY frontend/package.json ./package.json
RUN npm install
COPY frontend/ ./
# Expand the compressed 2027 player list at build time so the browser does not need decompression support.
RUN node --input-type=commonjs -e "const fs=require('fs');const zlib=require('zlib');const p='src/data/ipl2027AuctionPlayers.json';const d=JSON.parse(fs.readFileSync(p,'utf8'));let decoded;let lastError;for(const inflate of [zlib.inflateSync,zlib.inflateRawSync,zlib.gunzipSync]){try{decoded=inflate(Buffer.from(d.compressed,'base64')).toString('utf8');break;}catch(e){lastError=e;}}if(!decoded)throw lastError||new Error('Unable to decompress 2027 pool');const players=JSON.parse(decoded);if(!Array.isArray(players)||players.length!==Number(d.count))throw new Error('2027 auction pool validation failed');fs.writeFileSync(p,JSON.stringify({encoding:'json',count:players.length,source:d.source,players}));console.log('Validated and bundled '+players.length+' IPL 2027 auction players');"
ENV VITE_API_BASE_URL=/api
RUN npm run build

FROM python:3.12-slim AS app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8000
WORKDIR /app
COPY backend/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ ./
COPY --from=frontend-build /frontend/dist ./static
EXPOSE 8000
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
