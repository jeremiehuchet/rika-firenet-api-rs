FROM node:26@sha256:649bf8f021a612ea9e7f65ca019962367d0da8a51eda87f42ea53ccd2f280a5f
WORKDIR /mock
COPY package*.json ./
RUN npm ci --omit=dev
COPY src .
EXPOSE 3000
CMD [ "node", "server.js" ]
