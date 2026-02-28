ARG NODE_VERSION=24
FROM node:${NODE_VERSION}-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
COPY schema/amflow/common/package.json schema/amflow/common/package.json
COPY schema/amflow/client/package.json schema/amflow/client/package.json
COPY schema/amflow/server/package.json schema/amflow/server/package.json
COPY schema/http/package.json schema/http/package.json
COPY schema/persist/package.json schema/persist/package.json
COPY playlogClient-like/package.json playlogClient-like/package.json
COPY agvw-like/package.json agvw-like/package.json
COPY akashic-server/package.json akashic-server/package.json
COPY akashic-storage/package.json akashic-storage/package.json
COPY webapp/package.json webapp/package.json
COPY manager-server/package.json manager-server/package.json
RUN npm ci -w @yasshi2525/persist-schema

COPY . .
RUN npm run build -w @yasshi2525/persist-schema

FROM node:${NODE_VERSION}-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/schema/persist/package.json /app/schema/persist/package.json
COPY --from=build /app/schema/persist/prisma.config.ts /app/schema/persist/prisma.config.ts
COPY --from=build /app/schema/persist/dist /app/schema/persist/dist
COPY --from=build /app/schema/persist/prisma /app/schema/persist/prisma
COPY --from=build /app/package.json /app/package.json
COPY --from=build /app/node_modules /app/node_modules
COPY *.pem ./
RUN chown -R node:node .
USER node
CMD ["npm", "run", "migrate", "-w", "@yasshi2525/persist-schema"]
