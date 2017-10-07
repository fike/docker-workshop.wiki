Passos para criar app e linkar.

Criar o Dockerfile do app.py e falar dos passos da geração de imagem, mostrar os passos e layers


    # Use an official Python runtime as a parent image
    FROM python:2.7-slim
 
    # Set the working directory to /app
    WORKDIR /app
    
    # Copy the current directory contents into the container at /app
    ADD . /app
    
    # Install any needed packages specified in requirements.txt
    RUN pip install -r requirements.txt
    
    # Make port 80 available to the world outside this container
    EXPOSE 80
    
    # Define environment variable
    ENV NAME World
    
    # Run app.py when the container launches
    CMD ["python", "app.py"]
    

#docker build -t  hello 

Mostrar como é uma imagem, tags e IDs

#docker images


Mostrar tags docker build -t hello:1

#docker build -t hello:1

#docker images

Rodar o app e mostrar sem conexão com redis (não obrigatório para as pessoas rodarem juntos, apenas para mostrar a complexidade de rodar as coisas sem docker-compose

#docker run -d -p 4000:80 hello

Abrir o browser e mostrar que está sem conexão

Criar uma rede

#docker network create workshop

Bonus, mostrar dois containers comunicando

#docker run -it --name foo --network workshop debian bash
#ping bar

Num outro terminal

#docker run -it --name bar --network workshop debian bash
#ping foo

#docker run -d --name redis --network workshop redis

#docker run -d --name hello --network -p 4000:80 hello

Mostrar volumes 

#docker volume create workshop_data

#docker run --it -v workshop_data:/storage debian bash
#echo “Oi, consegue ler?“ > /storage/README

Rodar num outro terminal
#docker run --it -v workshop_data:/storage debian bash
#cat /storage/REAME
#echo “Sim, consigo ler!” >> /storage/README

Docker Compose

#cat << EOF >>
version: '3'
services:
  hello:
            build: .
    ports:
      - "4000"
    networks:
      - "workshop"
    labels:
      - "traefik.backend=hello"
      - "traefik.port=80"
      - "traefik.frontend.rule=Host:localhost"
  redis:
    image: "redis"
    networks:
      - "workshop"
  lb:
    image: traefik
    command: -c /dev/null --web --docker --docker.domain=localhost --logLevel=INFO
    ports:
      - 80:80
      - 8080:8080
    networks:
      - "workshop"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
        #- $PWD/traefik.toml:/etc/traefik/traefik.toml

networks:
  workshop:

volumes:
  workshop_data:
EOF

#docker-compose build

#docker-compose up 

Mostrar como pode escalar os containers usando o docker-compose com traefik

#docker-compose -f docker-compose-scale.yml up

Abrir o browser em http://localhost e reload algumas vezes

No outro terminal rodar docker-compose para aumentar instancias

#docker-compose -f docker-compose-scale.yml up -d --scale hello=5


