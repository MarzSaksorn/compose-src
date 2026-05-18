FROM nginx:stable-alpine
WORKDIR /etc/nginx

RUN rm -rf * && apk add bash htop micro  
COPY content/ ./

EXPOSE 81

CMD bash -c "mkdir /opt/app && cp -r /opt/app-src/* /opt/app/ && nginx && sleep infinity"
