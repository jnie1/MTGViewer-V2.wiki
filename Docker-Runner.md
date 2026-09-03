# When Building new image to ECR 

1. docker build --build-arg VITE_API_URL=http://mtgapi.ddns.net:8080/ -t mtg-viewer-v2:{version} .
2. docker tag mtg-viewer-v2:{version} 703641002716.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:{version}
# When pulling new image from ECR use this

2. docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest

- this will pull the latest image from ECR then

3. docker run -p 0.0.0.0:8080:8080 --env-file ./dev.env {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2

- There's an systemclt that runs the docker service on ec2 start up 

# When there's a new docker image 

- stop the docker_boot.service then pull the new docker image via docker pull <image>.latest
then restart the systemctl to rerun the latest docker image

* systemctl enable docker_boot.service
* systemctl start docker_boot.service
* systemctl stop docker_boot.service
* systemctl status docker_boot.service