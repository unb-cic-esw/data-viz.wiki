Este projeto usa a biblioteca [JSDoc](https://github.com/jsdoc3/jsdoc) para gerar a documentação automaticamente. 

Para instalar globalmente o JSDoc, execute o seguinte comando:

```shell
npm install -g jsdoc
```

Para instalar localmente,

```shell
npm install --save-dev jsdoc
```

A documentação corrente do projeto já está presente na pasta */docs*, bastando que se abra o arquivo *index.html* para acessar a documentação do projeto.

Para gerar a documentação de um arquivo, execute o seguinte comando:

```shell
jsdoc index.js -d docs
```

Este comando gerará a documentação para o arquivo index.js na pasta */docs*.