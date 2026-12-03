FROM node:lts-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# React reads REACT_APP_* variables at BUILD time, so it must be set before npm run build
ARG REACT_APP_SERVER_URL=http://localhost:30001
ENV REACT_APP_SERVER_URL=$REACT_APP_SERVER_URL
ENV REACT_APP_API_URL=$REACT_APP_SERVER_URL

RUN npm run build

RUN npm install -g serve

EXPOSE 3000

CMD ["serve", "-s", "build", "-l", "3000"]