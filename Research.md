https://towardsaws.com/build-push-docker-image-to-aws-ecr-using-github-actions-8396888a8f9e
https://stackoverflow.com/questions/34840137/how-do-i-deploy-updated-docker-images-to-amazon-ecs-tasks
https://github.com/researchsquare/run-ecs-task-action
https://medium.com/@andreas.pasch/automatic-public-dns-for-fargate-managed-containers-in-amazon-ecs-f0ca0a0334b5

## Flow

1. Build container and deploy image to aws ecr
2. Create a new task in the ecs service
3. Update dns record with new ip