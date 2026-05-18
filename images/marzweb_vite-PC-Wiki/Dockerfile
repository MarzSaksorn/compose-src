FROM node:current-slim
WORKDIR /opt/app

RUN apt update && apt install vim micro htop -y

EXPOSE 5174

CMD bash -c "cp -r /opt/web-src/* . && npm install && npm run build && npm run preview -- --host"