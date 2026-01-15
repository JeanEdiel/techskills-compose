# 1. Imagem base
FROM node:22-bullseye

# 2. Diretório de trabalho
WORKDIR /app

# 3. Instalação de dependências
# Copiamos package.json primeiro para aproveitar o cache do Docker
COPY package*.json ./
RUN npm install

# 4. Copia o código (necessário para o build inicial, 
# mas o bind mount vai sobrepor isso depois no desenvolvimento)
COPY . .

# 5. Expõe a porta padrão do Vite (5173)
EXPOSE 5173

# 6. Comando de inicialização
# O "--host" é OBRIGATÓRIO para liberar o acesso fora do container
CMD ["npm", "run", "dev", "--", "--host"]
