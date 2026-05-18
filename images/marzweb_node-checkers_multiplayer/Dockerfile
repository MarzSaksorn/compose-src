FROM node:current-slim
WORKDIR /opt/app

RUN apt update && apt install micro htop -y

EXPOSE 3000

CMD bash -c "cp /opt/node-src/* /opt/app -r && cp /run/secrets/ssl-cert /opt/app/ssl-cert && cp /run/secrets/ssl-key /opt/app/ssl-key && npm install && node server.js"