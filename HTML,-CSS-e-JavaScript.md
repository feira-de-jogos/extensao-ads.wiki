# HTML

O `HTML` (Linguagem de Marcação de Hipertexto) é a linguagem que estrutura o conteúdo da Web.

Abaixo temos a estrutura básica do HTML:

```HTML
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title></title>
</head>
<body>

</body>
```

## Elemento HTML

Em HTML nos temos os elementos e as partes que o formam:

1. Tag de abertura: a tag de abertura do elemento demarca o inicio de um elemento. A tag de abertura é representada com o nome do elemento entre `< >`.

1. Tag de fechamento: a tag de fechamento indica que o elemento acabou. A tag de fechamento é representada com o nome do elemento entre `</ >`.

1. Conteúdo: O que vai está dentro do elemento nós chamamos de conteúdo, no geral o conteúdo será texto.

> Alguns elementos não possuem tag de fechamento. Elemento que não possue tag de fechamento é chamado de elemento vazio 

### Exemplo de elementos:

- Botão: `<button> </button>` 
- Link: `<a href=""> </a>`
- Imagem: `<img src="" alt="">`
- Divisão: `<div> </div>` 

## head
É onde encontramos algumas configurações da página, colocamos um titulo para a página (dentro do elemento <tittle>) e onde referênciamos arquivos externos.

Exemplo de um arquivo de estilo aplicado a página (CSS):

```HTML
<head>
...
    <link rel="stylesheet" type="text/css" href="">
...
</head>
```

## body
Tudo o que deve aparecer na página deve estar no body. Textos, imagens, botões, entre outros.

# CSS
CSS (Cascading Style Sheets) é uma linguagem usada para descrever o estilo e a aparência de um documento HTML. Ele permite que você controle o layout, as cores, as fontes e muitos outros aspectos visuais de uma página web.

### Estrutura Básica do CSS
O CSS pode ser inserido de três formas em um arquivo HTML:
1. **Inline**: Usando o atributo ```style``` diretamente na tag HTML.
   ```
      <h1 style="color: blue;">Título em Azul</h1>
   ```
2. **Interno**: Dentro de uma tag ```<style>``` no cabeçalho do HTML.
   ```
   <style>
       h1 { color: blue; }
   </style>
   ```

3. **Externo**: Em um arquivo CSS separado, referenciado no ```<head>``` do HTML.
   ```<link rel="stylesheet" href="style.css">```

### Seletores CSS
Os seletores são usados para aplicar estilos a elementos HTML específicos. Aqui estão alguns tipos comuns:

- **Seletores de Tipo**: Aplica estilos a todos os elementos de um tipo específico. Exemplo: ```h1 { color: blue; }``` aplica o estilo a todos os ```<h1>```.
- **Seletores de Classe**: Usando um ponto (".") antes do nome da classe. Exemplo: ```.titulo { font-size: 24px; }```.
- **Seletores de ID**: Usando um "#" antes do ID. Exemplo: ```#banner { background-color: red; }```.
- **Seletores Combinados**: Combinação de seletores. Exemplo: ```h1.titulo { color: blue; }``` aplica o estilo apenas aos ```<h1>``` com a classe "titulo".

### Propriedades Comuns
- **"color"**: Define a cor do texto.
- **"background-color"**: Define a cor de fundo.
- **"font-size"**: Define o tamanho da fonte.
- **"margin"**: Define o espaço externo ao redor do elemento.
- **"padding"**: Define o espaço interno entre o conteúdo e a borda do elemento.

---
# JavaScript
JavaScript é uma linguagem de programação que permite adicionar interatividade e dinamicidade a páginas web. No contexto de jogos, como o Phaser, o JavaScript é usado para controlar a lógica do jogo, como movimentação de personagens, física, e interação do jogador.

### Estrutura Básica do JavaScript
O JavaScript pode ser inserido em um arquivo HTML de duas maneiras principais:
1. **Inline**: Dentro de uma tag ```<script>``` no próprio HTML.
   ```<script>
       console.log('Olá, Mundo!');
   </script>```
2. **Externo**: Em um arquivo ```.js``` separado, referenciado no HTML.
   ```<script src="js/mapa.js"></script>```

### Sintaxe Básica
- **Declaração de Variáveis**: Usamos "let", "const" ou "var" para declarar variáveis.
   ```
       let nome = 'João'; 
       const idade = 20;
    ```
- **Funções**: Usamos funções para agrupar blocos de código que podem ser reutilizados.
   ```
       function saudacao(nome) { 
          console.log('Olá, ' + nome); 
       }
    ```
- **Eventos**: São ações que o usuário pode realizar, como clicar em um botão ou pressionar uma tecla. Exemplo:
   ```
     document.getElementById('botao').addEventListener('click', function() { 
         alert('Botão clicado!'); }
     );
   ```

### JavaScript no Jogo
No Phaser, o JavaScript é usado para diversas funções, como por exemplo:
- **Criar cenas**: Como a cena de introdução, o jogo em si, e a cena de vitória.
- **Gerenciar objetos e sprites**: Criando e manipulando imagens no jogo.
- **Detecção de colisões**: Para saber quando o jogador encosta em um objeto, como uma plataforma ou inimigo.
- **Animações**: Controlar as animações dos personagens ou objetos no jogo.

Para saber mais sobre como é utilizado neste boilerplate, ver a página [Phaser 3](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3)