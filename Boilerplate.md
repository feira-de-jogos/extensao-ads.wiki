# Boilerplate

## O que é e como usamos?

O conceito de _boilerplate_ na programação refere-se a trechos de código padrão ou estruturais que são reutilizados em múltiplos projetos, sem necessidade de muitas modificações. No nosso projeto, o _boilerplate_ funciona como um esqueleto inicial para o desenvolvimento do jogo, fornecendo a estrutura básica necessária para seu funcionamento, como organização de arquivos, inicialização do ambiente e configurações de dependências.

Este esqueleto vai permitir que você se concentre mais no desenvolvimento das funcionalidades específicas do jogo, sem perder tempo com configurações e tarefas repetitivas de setup.

## Como usar ele?

Para utilizar o boilerplate, siga os passos abaixo para configurar o ambiente de desenvolvimento. Digite os seguintes códigos em um terminal:

<br>

1. Clonar o repositório
```
git clone https://github.com/feira-de-jogos/extensao-ads
``` 
2. Instalar dependências

```
npm install
```

<br>

Agora, vamos explicar oque cada parte do esqueleto significa para o seu jogo.


### Estrutura do projeto

A seguir, vamos explicar a função de cada pasta e arquivo dentro do _boilerplate_ para compreenda melhor a organização do código e onde colocar os recursos.

#### Pasta `assets`

Esta pasta é dedicada ao conteúdo visual do jogo. Aqui devem ficar todas as texturas, modelos, e recursos gráficos utilizados no jogo. A organização é fundamental para manter o projeto limpo e facilitar a reutilização dos arquivos.

Exemplos de arquivos que você pode encontrar ou colocar nesta pasta:
- `fundo.png` (imagem de fundo do jogo)
- `personagemX.png` (sprite do personagem X)
- `chão.png` (imagem de fundo para o chão)
- `plataforma.png` (imagem da plataforma do jogo)
- `inimigoY.png` (imagem do inimigo Y)

Manter os arquivos gráficos organizados na pasta `assets` ajuda a evitar confusão e facilita a manutenção e atualização dos recursos ao longo do desenvolvimento.

--- 

#### Pasta `js`

A pasta `js` contém o código JavaScript principal do projeto. É aqui onde você irá colocar a maior parte da lógica do seu jogo, incluindo o controle de personagens, movimentos, interações e outros comportamentos do jogo. A estrutura dessa pasta é fundamental para manter o código limpo e modular, permitindo fácil reutilização de funções e componentes.

### Arquivos principais


#### `index.html`

Este é o arquivo HTML principal que serve como o ponto de entrada para o seu jogo. Ele contém a estrutura básica da página e faz a inclusão dos arquivos necessários para o funcionamento do jogo, como bibliotecas externas, folhas de estilo e scripts.

O que você encontrará no `index.html`:

1. **Carregamento do [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3)**  
   O [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3) é uma das principais bibliotecas utilizadas para o desenvolvimento do jogo. Ele é carregado diretamente de um CDN (Content Delivery Network) no seguinte trecho:
   ```HTML
    <script type="text/javascript" src="https://github.com/phaserjs/phaser/releases/download/v3.80.1/phaser.min.js"></script>
   ```

2. **Inclusão de Arquivo CSS**  
   A folha de estilo (`style.css`) é linkada, o que permite personalizar a aparência do jogo. A configuração inicial é simples, definindo apenas a margem do corpo da página:
   ```HTML
   <link rel="stylesheet" type="text/css" href="./style.css">
   ```

3. **Inclusão de Scripts**  
   O arquivo `socket.io.js` é carregado para possibilitar a comunicação em tempo real, caso o jogo tenha funcionalidades de multiplayer ou interações entre servidores e clientes.
   ```HTML
   <script type="text/javascript" src="./socket.io/socket.io.js"></script>
   ```

4. **Início do Jogo**  
   O script principal que inicializa o jogo é o `index2.js`, que deve conter a lógica de inicialização do [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3) e as cenas do jogo:
   ```HTML
   <script type="module" src="./js/index2.js"></script>
   ```

5. **Comentários e Scripts adicionais**  
   Existem comentários no código para scripts adicionais e cenas do jogo, como exemplo de uma cena de abertura e a configuração geral, que podem ser ativados posteriormente, caso necessário.

Esse arquivo é o ponto central para o carregamento e execução do jogo, e serve como "interface" entre o código e o navegador.

---

#### `style.css`

Este arquivo é responsável pelo estilo visual do jogo, permitindo que você defina a aparência da página HTML e da interface do jogo. Embora, no exemplo atual, o arquivo esteja bem simples, ele já contém uma regra que remove a margem padrão do corpo da página:

```CSS
body {
    margin: 0;
}
```

Esse estilo básico garante que a área do jogo ocupe toda a tela sem bordas adicionais. À medida que o jogo se desenvolve, você pode adicionar mais regras CSS, como por exemplo, estilização de elementos da interface, personalização do fundo da página, ou até animações visuais para melhorar a experiência do jogador.

---

#### **`config.js`**

O arquivo `config.js` contém as configurações iniciais do jogo, especificamente para o [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3). Aqui, são definidos parâmetros fundamentais como o tipo de renderização (no caso, `Phaser.AUTO`, que automaticamente escolhe o melhor renderizador disponível), a largura e altura da tela do jogo, além das configurações de física (como a gravidade e se o modo de depuração está ativado).

- **Por que não precisam mexer**: Este arquivo contém configurações essenciais para o funcionamento do [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3) e da física do jogo. Os alunos não precisam alterar essas configurações, a menos que queiram mudar o comportamento do jogo (por exemplo, a resolução ou a gravidade).

---

#### **`index2.js`**

O arquivo `index2.js` é onde o jogo é realmente inicializado. Ele importa a configuração definida em `config.js`, assim como as cenas que vão ser usadas no jogo. O código configura a lógica de conexão com o servidor (utilizando o `socket.io`) e também inicializa as cenas do jogo. Além disso, o arquivo cuida da criação e controle do jogo em si, incluindo o gerenciamento de áudio e o uso de servidores STUN para conexões em tempo real.

- **Por que não precisam mexer**: Este arquivo contém a estrutura do jogo, incluindo as cenas e a inicialização do servidor de conexão. Os alunos não precisam mexer neste arquivo, a menos que estejam adicionando novas cenas ou funcionalidades específicas ao jogo.

---

No futuro, você poderá expandir esse arquivo com novos estilos à medida que o design do jogo for sendo aprimorado.

### Outros arquivos importantes

Além das pastas e arquivos principais, existem alguns arquivos de configuração que são essenciais para o funcionamento do projeto, mas que os alunos **não precisam alterar** diretamente.

#### `package.json`

Esse arquivo contém as dependências e configurações do projeto. Ele é importante para definir quais bibliotecas o projeto usa (como [Phaser](https://github.com/feira-de-jogos/extensao-ads/wiki/Phaser-3) para o jogo e Socket.io para comunicação em tempo real). Também define o comando para rodar o servidor.

- **Por que não precisam mexer**: O arquivo já está configurado para que o jogo funcione. Os alunos não precisam alterar nada aqui.

#### `package-lock.json`

Esse arquivo garante que todos os envolvidos no projeto usem as **mesmas versões** das bibliotecas, mesmo em computadores diferentes. Ele é criado automaticamente quando as dependências são instaladas.

- **Por que não precisam mexer**: O arquivo é gerado pelo npm e não precisa de alterações manuais. Ele mantém tudo funcionando direitinho, sem interferência dos alunos.

### `.eslintrc`

Esse arquivo é uma configuração do ESLint, uma ferramenta que ajuda a garantir que o código siga boas práticas e evite erros comuns.


- **Por que não precisam mexer**: Este arquivo já está configurado para ajudar na qualidade do código sem gerar erros desnecessários. Os alunos não precisam mexer nele, a menos que queiram adicionar novas regras de estilo.


Esses arquivos são essenciais para o funcionamento do projeto, mas os alunos não precisam se preocupar com eles durante o desenvolvimento do jogo.


