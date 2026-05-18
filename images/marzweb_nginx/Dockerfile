FROM nginx:stable-alpine
WORKDIR /etc/nginx

RUN rm -rf * && apk add micro bash htop
COPY content/ ./

EXPOSE 80 
EXPOSE 443

CMD bash -c "nginx && sleep infinity"