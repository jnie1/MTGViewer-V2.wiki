# When there's a new docker image 

* docker pull {uri from console}

this will pull from the latest 

# if you get an error make sure you run 

* aws ecr get-login-password --region <your-region> | docker login --username AWS --password-stdin <your-aws-account-id>.dkr.ecr.<your-region>.amazonaws.com

# Stop the current systemctl of docker_boot.service

* sudo systemctl stop docker_boot.service 

# update the inner file with the latest uri 

* sudo systemctl daemon-restart
* sudo systemctl start docker_boot.service

# this will update the service to the updated uri and start the service.