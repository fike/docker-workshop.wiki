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

    Gera a imagem com diversos label
    #docker build -t hello:2 --label app=hello --label MAINTAINER="Foo bar <foo@bar.com>"  --label build=1 .

    Lista as imagens
    #docker images

5 - Para acessar uma porta dentro de um container é necessário passar para o Docker quais portas serão expostas. O app do workshop roda na porta 80/TCP, para acessar essa porta é necessário dizer para o Docker qual porta externa será mapeada. O parâmetro de mapeamento de porta é sempre POR_EXTERNA:PORTA_INTERNA.

    #docker run -d -p 4000:80 hello

O site estará disponível via http://localhost:4000 ou um pequeno link no play-with-docker com o número 4000.

![](https://lh5.googleusercontent.com/aCw9pUcku2v52X_YO9Ef-XpFfQmfPsiyYp6d180McUduI5vNL_0_rppJaR3w-lZRIzxDHVyi=w1920-h970)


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