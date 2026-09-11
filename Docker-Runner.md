## Push New Image 

```bash
docker build --tag mtg-viewer-v2:latest --build-arg VITE_API_URL=http://mtgviewer.ddns.net/ .
```

### Running the Image

```bash
docker run --publish 0.0.0.0:80:8080 --env-file ./dev.env {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

### AWS Auth Fix

* aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <your-aws-account-id>.dkr.ecr.<your-region>.amazonaws.com

## Deploy New Image on EC2

1. pull new image
2. stop the docker_boot.service then pull the new docker image via docker pull then restart the systemctl to rerun the latest docker image
    * systemclt that runs the docker service on ec2 start up 

### Pulling new image from ECR

```bash
docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

```bash
systemctl enable docker_boot.service
systemctl daemon-restart
systemctl start docker_boot.service
systemctl stop docker_boot.service
systemctl status docker_boot.service
```