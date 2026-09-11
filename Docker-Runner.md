# When Building new image to ECR 

```bash
docker build --tag mtg-viewer-v2:latest --build-arg VITE_API_URL=http://mtgviewer.ddns.net/ .
```

# When pulling new image from ECR use this

- this will pull the latest image from ECR

```bash
docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

* running the image

```bash
docker run --publish 0.0.0.0:80:8080 --env-file ./dev.env {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

- There's an systemclt that runs the docker service on ec2 start up 

# When there's a new docker image  

```bash
docker pull {uri from console}
```

- stop the docker_boot.service then pull the new docker image via docker pull then restart the systemctl to rerun the latest docker image

```bash
systemctl enable docker_boot.service
systemctl daemon-restart
systemctl start docker_boot.service
systemctl stop docker_boot.service
systemctl status docker_boot.service
```