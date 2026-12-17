FROM node:26@sha256:70abf790b2a5d932cc4533b4cfedf86934c15d174271d089eb6aadfda9abaa92
WORKDIR /mock
COPY package*.json ./
RUN npm ci --omit=dev
COPY src .
EXPOSE 3000
CMD [ "node", "server.js" ]
