Phaser é um framework de jogos HTML5 que visa ajudar os desenvolvedores a fazer jogos HTML5 poderosos e muito rapidamente. Ele foi criado especificamente para aproveitar os benefícios dos navegadores modernos, tanto computadores quanto celulares.

Para conhecer mais da ferramenta é interessante ler a [documentação](https://docs.phaser.io/phaser/getting-started/what-is-phaser)

## Função preload( )

Todos os recursos que precisarmos para a criação do nosso jogo precisa ser carregada anteriormente no nosso código. Você faz isso colocando chamadas para o Phaser Loader dentro de uma função chamada `preload`. O PHaser automáticamente irá procurar por essas chamadas desses recursos quando o jogo for iniciado.

Exemplo de código da função `preload` dado pelo Phaser:

```JS
function preload()
{
    this.load.image('sky', 'assets/sky.png');
    this.load.image('ground', 'assets/platform.png');
    this.load.image('star', 'assets/star.png');
    this.load.image('bomb', 'assets/bomb.png');
    this.load.spritesheet('dude', 
        'assets/dude.png',
        { frameWidth: 32, frameHeight: 48 }
    );
}
```

Nessas funções acima onde carregamos imagens, ela é recebe dois parâmetros, o primeiro sendo a chave para o elemento (ex. `sky`), já o segundo sendo o caminho onde o recurso se encontra nos seus arquivos (ex. `assets/sky.png`). A chave que nomeia o elemento ela é de escolha do desenvolvedor, porém é recomendável sempre deixar claro o que está sendo representado para facilitar o entendimento dos códigos.

## Função create( )

Com os elementos anteriormente carregados, é possível criar os objetos para aparecerem na sua tela utilizando a função chamada `create`. A ordem de escrita dos elementos na função `create`, determina a ordem que eles aparecerão no navegador, ou seja, adicionar uma imagem após outra fará com que ocorra uma sobreposição.

Exemplo de código da função `create` dado pelo Phaser:

```JS
function create ()
{
    this.add.image(400, 300, 'sky');
    this.add.image(400, 300, 'star');
}
```

Nessas funções acima temos passamos os valores 400 e 300 que representão as coordenadas dos eixos X e Y respectivamente. Todos os objetos do jogo são posicionados com base em seus centros.

> **Dica:** Você pode usar setOriginpara mudar isso. Por exemplo, o código: `this.add.image(0, 0, 'sky').setOrigin(0, 0)` iria redefinir a posição de desenho da imagem para o superior esquerdo.

## Função update( )

Diferente das outras funções onde só vai ocorrer no momento que o jogo é aberto, a função `update` funciona como um loop (o código irá se repetir a todo momento), então aqueles trechos de código que precisaram ser executados a todo momento, precisam ser inseridos na função `update`.

Exemplo de código da função `update` do [boilerplate](https://github.com/feira-de-jogos/extensao-ads/wiki/Boilerplate):

```JS
update() {
    let cursors = this.input.keyboard.createCursorKeys();

    if (cursors.left.isDown) {
        this.player.setVelocityX(-160);

        this.player.anims.play("left", true);
    } else if (cursors.right.isDown) {
        this.player.setVelocityX(160);

        this.player.anims.play("right", true);
    } else {
        this.player.setVelocityX(0);

        this.player.anims.play("turn");
    }

    if (cursors.up.isDown && this.player.body.touching.down) {
        this.player.setVelocityY(-330);
    }
}
```

No código acima podemos ver como funciona a detecção das teclas do teclado para a movimentação do jogador.

