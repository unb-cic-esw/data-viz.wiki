Seu sistema precisa ter [Node.js](https://nodejs.org/en/download/package-manager/) v9.x (preferencialmente) ou v8.x (mínimo) e npm instalados. 

O projeto utiliza a biblioteca [chartjs-node](https://github.com/vmpowerio/chartjs-node), que requer a instalação da biblioteca Cairo em seu sistema, guias de como instalar podem ser encontrados [clicando aqui](https://cairographics.org/download/).

Também é necessário que seu sistema possua MongoDB instalado, instruções de como instalá-lo podem ser encontradas no site [Install MongoDB](https://docs.mongodb.com/manual/installation/).

Uma parte do projeto (visualização de planilhas Google) precisa de uma chave de autenticação para usar a Google API. Para conseguir as credenciais, acesse o [Console de Desenvolvedores](https://console.developer.google.com/). Selecione o projeto do grupo `resocie-data-viz`, clique em *APIs & auth* e em seguida em *credentials*, e crie sua credencial ou escolha uma existente.

Mais informações de como funciona a autenticação em Oauth2 das APIs do Google podem ser encontradas no seguinte link:

[Google API Node JS Client](https://github.com/google/google-api-nodejs-client#authorizing-and-authenticating)