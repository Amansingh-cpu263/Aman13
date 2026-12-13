# My Docker Learning

## 1. Docker Version
docker --version

## 2. Docker Images
docker pull nginx
docker images

## 3. Docker Contq!
ainers
docker ps
docker ps -a

## 4. Create One Container
docker run -d --name web1 -p 8081:80 nginx

## 5. Create Two Containers
docker run -d --name web2 -p 8082:80 nginx

## 6. My Nginx Image
nginx:stable-alpine3.24-slim

## 7. Container Management
docker stop web1
docker start web1
docker restart web1
docker logs web1

## 8. Delete Container
docker rm -f web1
