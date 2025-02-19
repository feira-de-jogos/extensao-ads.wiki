Relembrando alguns pontos sobre Linux:

* Shell: É o programa que interpreta comandos do Linux;
* Arquivos não precisam de extensão, os arquivos ocultos são representados com um ponto (.) antes do nome;
* case sensitive: Caracteres maiúsculos ou minúsculos são diferentes;
* tab completion: Ao apertar tab, o shell completa o texto;
* Terminais: ctrl + alt + fn (n = 1, 2, 3, ..., 6), sendo o 1, o modo gráfico;
* Comando 'man': manual do sistema. É possível usar o --help também, são parecidos.

| Comando | Descrição |
| -- | -- |
| man <comando> | Manual do comando |
| setas cima e baixo | Navegação |
| q | Sai do manual|
| g | Primeira linha |
| G | Última linha |
| /texto | Procurar 'texto' |

* Alguns outros comandos importantes

|Comando | Descrição |
| -- | -- |
| pwd | lista o diretório atual |
| history [opções] | lista o histórico dos comandos utilizados |
| clear | apaga os dados presentes na tela |
| reset | reinicia o terminal |
| cd <diretorio> | muda de diretório corrente para o diretório escolhido |
| ls [opções][diretorio] | lista os arquivos do diretório atual |
| cp [opções][origem][destino] | copia de origem para destino |
| mv [opções][origem][destino]| move de origem para destino |
| mkdir [opções][diretório] | cria a pasta diretório |
| rm [opções][arquivo] | remove o arquivo |
| rmdir [opções][diretório] | remove o diretório |
| cat [arquivo] | lista o conteúdo do arquivo |
| reboot | reinicia o computador |
| halt | desliga o computador |

E assim por diante...

* Diretórios importantes:

| Diretório | Símbolo |
| -- | -- |
| Raiz | / |
| Home | ~ |
| Atual | . |
| Superior | .. |
| Anterior | - |

* Gerenciamento de pacotes
Exemplo de comandos para instalação e remoção de pacotes:

| Comando |
| -- |
| sudo apt-get update |
| sudo apt-get install nome-do-pacote |
| sudo apt-get remove nome-do-pacote |

Saiba mais em [Entendendo o Gerenciamento de Pacotes no Linux](https://guialinux.com.br/entendendo-o-gerenciamento-de-pacotes-no-linux/)


Diferença entre linguagem compilada e interpretada, saber como rodar um arquivo compilado ou interpretado (não tem a ver com saber programar)

Gerenciamento de pacotes (APT), usar IP (rota, endereçamento, …), etc


---
SO: sockets/portas, processos, usuários, permissões, saber diferenciar as portas