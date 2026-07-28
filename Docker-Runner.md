When pulling new image from ECR use this

docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest

this will pull the latest image from ECR then

docker run -p 0.0.0.0:8080:8080 --env-file ./dev.env 703641002716.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2