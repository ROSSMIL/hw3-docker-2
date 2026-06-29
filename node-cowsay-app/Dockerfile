FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production
COPY package.json ./
RUN npm install
COPY app.js ./
CMD ["npm", "start"]