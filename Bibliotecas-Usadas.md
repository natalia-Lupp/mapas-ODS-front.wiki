
# Bibliotecas e Comandos de instalação:

Aqui estamos colocando algumas das principais bibliotecas e configurações efetuadas para o desenvolvimento do prototipo inicial do projeto MapasODS front

## Orientações Basicas
O angular utilizado no projeto foi o CLI que pode ser instalado no projeto via

```
npm install –g @angular/cli

```

Já o servidor deve rodar pelo comando

```
ng s -o

```

O projeto é executado na porta 4200 

podendo rodar o servidor pelo comando

```
ng s -o

```

Deve tambem instalar o TaillWind com o DasyUI

```
npm install tailwindcss @tailwindcss/postcss postcss daisyui --force

```

e a cada nova iteração com o progeto é interesante rodar o comando

## Biblioteca de PDF e Orientações

O prototipo faz uso de 2 bibliotecas para gerar o pdf de relatorio, elas podem ser instaçada via

```
npm install html2pdf.js

```
```
npm install jspdf jspdf-autotable

```
Essas bibliotecas assim como outra possuem um conflito com o TaillWind e DasyUI por isso elas devem passar parametros de utilização como preto e branco então ainda não achamos uma bibliotecaque consiga imprimir os graficos ser uma perda de qualidade viavel.