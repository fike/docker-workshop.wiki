Este é um workshop de introdução ao Docker, o app usado neste workshop é basicamente o hello world em python da documentação oficial da Docker. Siga os passos abaixo, converse com outras pessoas que estão participando do workshop e/ou com os responsáveis sobre qualquer dúvida sobre os passos.

1 - Clonar o repositório Git do workshop

    #git clone https://github.com/fike/docker-workshop.git
    #cd docker-workshop

2 - O docker gera as imagens de containers através das instruções contidas no [Dockerfile](https://docs.docker.com/engine/reference/builder/). Para criar uma image usando Dockerfile usa-se o comando **docker build**. O -t é para definir o nome da imagem (tag).
    
    #docker build -t hello .

**Bônus**: Uma leitura posterior é recomendada no "[Best practices for writing Dockerfiles](https://docs.docker.com/engine/userguide/eng-image/dockerfile_best-practices/)"

3 - A imagem criada será criada no computador onde foi executado o docker build, as imagens em cache/armazenadas podem ser visualizadas usando o comando abaixo:

    #docker images

4 - Se quiser gerar novamente uma imagem e manter a anterior com o mesmo nome, pode-se definir uma tag no momento da geração da imagem.

    #docker build -t hello:1 .

**Bônus**: Uma boa prática recomendada para gerenciar versão da imagem, mantenedor da imagem e qualquer outras informação; recomendá-se usar o LABEL no Dockerfile ou usar o parâmetro --label

    Gerar a imagem com diversos label
    #docker build -t hello:1 --label app=hello --label MAINTAINER=Foobar --label build=1 .

    Listar as imagens
    #docker images

5 - Rodar o app e mostrar sem conexão com redis (não obrigatório para as pessoas rodarem juntos, apenas para mostrar a complexidade de rodar as coisas sem docker-compose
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
    
    #docker-compose build

    #docker-compose up 

Mostrar como pode escalar os containers usando o docker-compose com traefik

    #docker-compose -f docker-compose-scale.yml up

Abrir o browser em http://localhost e reload algumas vezes

No outro terminal rodar docker-compose para aumentar instancias
    
    #docker-compose -f docker-compose-scale.yml up -d --scale hello=5

    #docker inspect

    #docker system prune
 
    #docker rm $(docker ps -a -q -f status=exited)

    #docker run  --rm -v "$PWD":/d/helloworld -w /d/helloworld golang go build helloworld.go