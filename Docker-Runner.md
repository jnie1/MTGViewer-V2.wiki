## Push New Image 

### Building

```bash
docker build --tag mtg-viewer-v2:latest --build-arg VITE_API_URL=http://mtgviewer.ddns.net/ .
```

### Running the Image

```bash
docker run --publish 0.0.0.0:80:8080 --rm --env-file ./dev.env {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

### AWS Auth Fix

```bash
aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <your-aws-account-id>.dkr.ecr.<your-region>.amazonaws.com
```

## Deploying on EC2

### Pulling new image from ECR

```bash
docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest
```

### Systemd Update

systemclt runs the docker service on ec2 start up 

```bash
systemctl stop docker_boot.service
systemctl disable docker_boot.service

# update service with new image uri

systemctl enable docker_boot.service
systemctl daemon-restart
systemctl start docker_boot.service
systemctl status docker_boot.service
```