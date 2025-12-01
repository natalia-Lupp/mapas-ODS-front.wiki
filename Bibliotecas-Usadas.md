
# Bibliotecas e Comandos de instalação:

Aqui estamos colocando algumas das principais bibliotecas e configurações efetuadas para o desenvolvimento do prototipo inicial do projeto MapasODS front

## Orientações Basicas

O angular utilizado no projeto foi o CLI que pode ser instalado no projeto via

```
npm install –g @angular/cli
```
depois dar o comando 

```
npm init
```
Para gerar o node Modules e a cada nova item instalado é recomendado rodar o comando novamente apos excluir a pasta do node modules anterior

Já o servidor deve rodar pelo comando

```
ng s -o
```

O projeto é executado na porta 4200

## Framework

Deve tambem instalar o TaillWind com o DasyUI

```
npm install tailwindcss @tailwindcss/postcss postcss daisyui --force
```
Depois ir para o arquivo .postcssrc.json criado apos instalar o TailWind com o DaisyUI

e deve passar a notação

{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}


E depois rode o comando

```
npx tailwindcss init
```

e depois vá ao arquivo tailwind.config.js e passe o configuração


```javascript
    /** @type {import('tailwindcss').Config} */
    module.exports = {
      content: [
        "./src/**/*.{html,ts}",
      ],
      theme: {
        extend: {},
      },
      plugins: [require('daisyui')],
    }
    ```

Faça o import do TaillWind no CSS Global

@import "tailwindcss/base";
@import "tailwindcss/components";
@import "tailwindcss/utilities";


Depois disso pode rodar o comando ng s -o novamente

## Biblioteca de PDF e Orientações

O prototipo faz uso de 2 bibliotecas para gerar o pdf de relatorio, elas podem ser instaçada via

```
npm install html2pdf.js
```

```
npm install jspdf jspdf-autotable
```

Essas bibliotecas assim como outra possuem um conflito com o TaillWind e DasyUI por isso elas devem passar parametros de utilização como preto e branco então ainda não achamos uma bibliotecaque consiga imprimir os graficos ser uma perda de qualidade viavel.