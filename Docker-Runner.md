When pulling new image from ECR use this

docker pull {ecr id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest

this will pull the latest image from ECR then

docker run -e DB_USER -e DB_PASSWORD -e DB_NAME -e DB_HOST -e DB_PORT -e DB_SSLMODE -e CLIENT_ORIGIN -p 0.0.0.0:8080:8080 {ECR id}.dkr.ecr.us-east-1.amazonaws.com/mtg/mtg-viewer-v2:latest