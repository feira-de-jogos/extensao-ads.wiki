# Boilerplate

## O que é e como usamos?

O conceito de _boilerplate_ na programação refere-se a trechos de código padrão ou estruturais que são reutilizados em múltiplos projetos, sem necessidade de muitas modificações. No nosso projeto, o _boilerplate_ funciona como um esqueleto inicial para o desenvolvimento do jogo, fornecendo a estrutura básica necessária para seu funcionamento, como organização de arquivos, inicialização do ambiente e configurações de dependências.

Este esqueleto vai permitir que você se concentre mais no desenvolvimento das funcionalidades específicas do jogo, sem perder tempo com configurações e tarefas repetitivas de setup.

## Como usar ele?

Para utilizar o boilerplate, siga os passos abaixo para configurar o ambiente de desenvolvimento. Digite os seguintes códigos em um terminal:

<br>

1. Clone o repositório

  ```bash
  git clone https://github.com/link/para/o/repositório
  ```

2. Instalação

  ```bash
  npm install
  ```

3. Executando

  ```bash
  npm start
  ```

4. O jogo irá rodar na [porta 3000](http://localhost:3000/) no seu navegador.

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

A pasta `js` contém o código JavaScript principal do projeto. Aqui você encontrará o arquivo responsável pela inicialização do jogo, o controle das cenas e a comunicação com o servidor. O código é modularizado, e você irá adicionar a maior parte da lógica do seu jogo nesta pasta.

### Arquivos principais

#### `index.js`

Este é o arquivo principal que inicializa o jogo. Ele lida com a configuração do **Phaser**, o carregamento das cenas e a comunicação em tempo real com o servidor.

1. **Configuração do Phaser**  
   O jogo é inicializado com as configurações definidas em `config/config.js`. O código cria uma nova instância de `Phaser.Game` e a configura com o objeto de configuração.

2. **Carregamento de Cenas**  
   As cenas do jogo são carregadas e organizadas. As cenas são configuradas através do método `this.scene.add()`, e a primeira cena é iniciada com `this.scene.start()`. Isso permite um controle completo sobre o fluxo do jogo.

3. **Comunicação em Tempo Real com Socket.io**  
   O código configura a comunicação em tempo real com o servidor usando **Socket.io**, o que pode ser fundamental para jogos multiplayer ou interações entre servidores e clientes. Dependendo do ambiente (produção ou desenvolvimento), são configurados servidores **STUN** ou **TURN** para comunicação de mídia em tempo real (WebRTC).

4. **Controle de Áudio**  
   A configuração de áudio é feita diretamente no `index.js`, onde um elemento de áudio da página HTML é selecionado para o controle de sons do jogo.

O arquivo também começa com um exemplo de inicialização do jogo para que o aluno se baseie melhor.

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

## Rodando o projeto com Docker (usando Bun)

Agora, se você deseja rodar o projeto dentro de um contêiner Docker, o **Bun** será utilizado para gerenciar as dependências e rodar o servidor. O Docker vai garantir que o ambiente seja configurado de maneira consistente, independentemente de onde o projeto seja executado. Isso é útil para evitar problemas de configuração local e garantir que todos os alunos usem a mesma versão do ambiente.

#### O que o Docker fará:

1. **Instalar o Bun**: O Docker irá utilizar a imagem do **Bun** (um gerenciador de pacotes rápido e eficiente) para instalar as dependências do projeto.
2. **Instalar as dependências**: O Bun instalará automaticamente todas as dependências definidas no arquivo `package.json`.
3. **Rodar o servidor**: O servidor será iniciado com o Bun dentro do contêiner Docker, permitindo que você rode o projeto de maneira isolada e configurada corretamente.

#### Passos:

1. **Construir a imagem Docker**

   Primeiro, você precisa construir a imagem Docker utilizando o comando:

   ```bash
   docker build -t nome-da-imagem .
   ```
   Esse comando irá criar a imagem do Docker com base nas instruções do Dockerfile. O Dockerfile já está configurado para usar o Bun para instalar as dependências e iniciar o servidor.
2. **Rodar o contêiner Docker**

    Após a construção da imagem, você pode rodar o contêiner com o comando:

   ```bash
   docker run -p 3000:3000 nome-da-imagem
   ```
   Isso iniciará o servidor dentro do contêiner Docker e o mapeará para a porta 3000 na sua máquina local, permitindo que você acesse o projeto via http://localhost:3000.

### O que muda no ambiente de desenvolvimento

- **Localmente (usando Node.js e npm)**: Se você optar por rodar o projeto sem Docker, usará **Node.js** com **npm**. Nesse caso, o comando `npm install` é utilizado para instalar as dependências, e o servidor é iniciado com `npm start`.

- **Com Docker (usando Bun)**: Quando você utiliza Docker, o **Bun** será o responsável por gerenciar as dependências e rodar o servidor. O processo será totalmente automatizado dentro do contêiner Docker, sem a necessidade de interagir com o gerenciador de pacotes localmente.



Esses arquivos são essenciais para o funcionamento do projeto, mas os alunos não precisam se preocupar com eles durante o desenvolvimento do jogo.


