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
RUN npm ci -w @yasshi2525/akashic-server

COPY . .
RUN npm run build:all -w @yasshi2525/akashic-server

FROM node:${NODE_VERSION}-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3032
COPY --from=build /app/schema/persist/package.json /app/schema/persist/package.json
COPY --from=build /app/schema/persist/dist /app/schema/persist/dist
COPY --from=build /app/schema/amflow/common/package.json /app/schema/amflow/common/package.json
COPY --from=build /app/schema/amflow/common/dist /app/schema/amflow/common/dist
COPY --from=build /app/schema/amflow/client/package.json /app/schema/amflow/client/package.json
COPY --from=build /app/schema/amflow/client/dist /app/schema/amflow/client/dist
COPY --from=build /app/playlogClient-like/package.json /app/playlogClient-like/package.json
COPY --from=build /app/playlogClient-like/dist /app/playlogClient-like/dist
COPY --from=build /app/akashic-server/package.json /app/akashic-server/package.json
COPY --from=build /app/akashic-server/dist /app/akashic-server/dist
COPY --from=build /app/package.json /app/package.json
COPY --from=build /app/node_modules /app/node_modules
COPY *.pem ./akashic-server
RUN chown -R node:node .
EXPOSE ${PORT}
USER node
CMD ["npm", "run", "run", "-w", "@yasshi2525/akashic-server"]
