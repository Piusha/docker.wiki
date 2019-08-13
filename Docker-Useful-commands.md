**1. Run docker images**

docker run [-d run as deamon] [--name custom name] <name> <localport:container_port> <image_name>

docker run -d --name web1 80:80 nginx


**2. See Docker containers **

docker ps [ -a with all stopped continers]

**3. Login in to Docker continer**

docker exec -ti <Container name> /bin/bash 


**4. Mount code with container**

docker run 80:80 nginx -v <Host DIR>:<nginx dir>

**5. Docker mongo**

sudo docker run --name mongo_iplaydeal  -p 27017:27017  -d mongo

**6. Elasticsearch **

`docker run -d --name elas.loc -p 9200:9200  -Ediscovery.zen.minimum_master_nodes=1 elasticsearch`

Projects
`docker run --name nginx -p 8080:80 -v /your_code_directory:/data/www -d skiychan/nginx-php7`
`docker run --name payment_dptc -p 8080:80 -v /Volumes/loc/Projects/apps/payment.dptc.loc:/data/www -d skiychan/nginx-php7`


`docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=rootpass -d mysql:tag`

`docker run --name mysql --link some-mysql:mysql -d application-that-uses-mysql`

`sudo docker run --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=rootpass -d mysql:5.7`
`sudo docker run --name redis -d redis 6379:6379  172.17.0.2`

`docker run -d --name=nginx-php-test1 -p=80:80 -v /Users/clarence/docker-data/nginx-php-1/www/default:/var/www/html skywidesoft/nginx-php7-fpm`


`docker run --name myroombooking -p 80:80 -v skiychan/nginx-php7`

**To start again after a reboot:**

docker start ubuntu

docker exec -it ubuntu bash

**If you want save your changes:**

docker commit ubuntu

docker images

**See the unnamed image and:**

docker tag <imageid> myubuntu

**Then you can run another container using your new image.**

docker run -it --name myubuntu myubuntu bash

**Or replace the former**

docker stop ubuntu

docker rm ubuntu

docker run -it --name ubuntu myubuntu bash

docker inspect <container ID>


Docker Networks

Create container network

**Remove None **

docker rmi $(docker images -f "dangling=true" -q)