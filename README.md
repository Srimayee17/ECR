# Hello ECR 🚀

A minimal static web app served by Nginx in a Docker container, pushed to Amazon ECR.

## Run locally
```bash
docker build -t hello-ecr:1.0 .
docker run --rm -p 8080:80 hello-ecr:1.0
