docker build -t hola-nube:latest .
docker run -d --name hola-nube -p 80:80 hola-nube:latest
