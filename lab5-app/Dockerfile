FROM node:24-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY index.js ./
 
FROM gcr.io/distroless/nodejs24-debian12:nonroot
WORKDIR /app
COPY --from=build /app /app
USER 65532:65532
EXPOSE 3000
CMD ["index.js"]

cd /workspaces/devsecops-labs-user21
printf 'node_modules\ncoverage\ntests\nk8s\n' > lab5-app/.dockerignore
docker build -t lab5-app:local lab5-app
docker run --rm -p 3000:3000 -e APP_SECRET=test lab5-app:local
