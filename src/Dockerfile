# IMAGEM BASE
FROM ubuntu
# INSTALAÇÃO DO NODE
RUN apt update && \
    apt install curl --yes && \
    curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y nsolid
# CRIAÇÃO DO DIRETÓRIO DE TRABALHO
WORKDIR /app
# COPIA DOS ARQUIVOS DO /src PARA /app
COPY . .
# INSTALA AS DEPENDENCIAS DO PROJETO
RUN npm install
# INICIA A APLICAÇÃO COM O ENTRYPOINT
ENTRYPOINT ["node", "server.js"]
# EXPOE A PORTA 80 DA APLICAÇÃO
EXPOSE 8080