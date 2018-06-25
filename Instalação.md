Garanta que todos os [pré-requisitos](https://github.com/unb-cic-esw/data-viz/wiki/pré-requisitos) foram completados

O primeiro passo para executar o código deste repositório consiste em clona-lo localmente.

```shell
git clone https://github.com/unb-cic-esw/data-viz.git
```

Logo após, precisamos instalar as dependências do projeto. No seu terminal, 
digite o seguinte comando:

```shell
npm install
```

Entre na página de credencials no painel da Google API e baixe a credencial de sua escolha, salve-a na pasta `config` como `credentials.json`.

Renomeie o arquivo de configurações `.env.example` para `.env`, executando `mv .env.example .env`, abra-o e altere os dados preenchendo com as configurações de sua máquina.

```
# Ambiente de desenvolvimento
# Aconselhado: development
NODE_ENV=<env>

# Porta do servidor
# Aconselhado: port={0, 65536}
PORT=port

# Host do servidor de MongoDB
# 'data-viz' é o nome do banco de dados
MONGO_HOST=mongodb://localhost/data-viz

# Porta aberta pelo servidor Mongo
# Default pelo MongoDB: 27017
# Verificar a porta utilizada
MONGO_PORT=portMDB

```

Após a instalação das dependências, a escrita do arquivo de credenciais e o de configurações execute o projeto com:

```shell
npm start
```

O projeto estará rodando em

```shell
http://localhost:3000
```

Ou na porta definida em `.env`: `PORT=port`.

### Ubuntu
Caso esteja usando o Ubuntu, há um detalhe que deve ser chamado à atenção: instalação da biblioteca Cairo. É preciso instalar as suas dependências. Por isso, deve-se executar este comando:

```
sudo apt-get install libcairo2-dev libjpeg8-dev libpango1.0-dev libgif-dev build-essential g++
```