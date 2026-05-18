FROM node:current-slim
WORKDIR /opt/app

RUN apt update && apt install micro htop -y

EXPOSE 5173

CMD bash -c  "cp -r /opt/web-src/* /opt/app/ && npm install && npm run build && npm run preview -- --host && sleep infinity"
