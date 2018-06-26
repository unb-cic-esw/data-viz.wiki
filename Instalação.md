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

Crie um arquivo de configurações chamado `.env`, abra-o e insira os dados preenchendo com as configurações de sua máquina de acordo com o seguinte modelo:

```
NODE_ENV=<env>
PORT=<port>
MONGO_HOST=<host>
MONGO_PORT=<mongoPort>
```
Onde cada variável significa:
- `<env> : Ambiente de execução, `development` para desenvolvimento ou `production` para produção.
- `<port>`: Porta onde o servidor vai ser acessado
- `<host>`: Endereço para acessar o banco de dados MongoDB, se for localhost use `mongodb://localhost/data-viz`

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