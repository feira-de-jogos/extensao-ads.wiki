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
| pwd | lista o diretório atual |  |
| history | lista o histórico dos comandos utilizados |
| clear | apaga os dados presentes na tela |
| reset | reinicia o terminal |
| cd | muda de diretório corrente para o diretório escolhido, exemplo ```cd ~``` muda para Home |
| ls | lista os arquivos do diretório atual, algumas opções podem ser vistas [aqui](https://guialinux.uniriotec.br/ls/) |
| cp | copia arquivos, veja opções e exemplos [aqui](https://guialinux.uniriotec.br/cp/) |
| mv | move arquivos, veja opções e exemplos [aqui](https://guialinux.uniriotec.br/mv/)|
| mkdir | cria diretório |
| rm | remove arquivos, com a opção -r é possível remover diretórios e subdiretórios, veja mais opções e exemplos [aqui](https://guialinux.uniriotec.br/rm/)|
| rmdir | remove o diretório (se estiver vazio) |
| cat | lista o conteúdo de um arquivo |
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

## Gerenciamento de pacotes
Exemplo de comandos para instalação e remoção de pacotes:

| Comando |
| -- |
| sudo apt-get update |
| sudo apt-get install nome-do-pacote |
| sudo apt-get remove nome-do-pacote |

Saiba mais em [Entendendo o Gerenciamento de Pacotes no Linux](https://guialinux.com.br/entendendo-o-gerenciamento-de-pacotes-no-linux/)

## Usuários e Permissionamento
### CHMOD
Muda a permissão de acesso a um arquivo ou diretório

| Comando |
| -- |
| chmod [opções][permissões][arquivo] |

* Opções interessantes: R (recursive)
* Permissões: 
** ugoa -> Dono (u), Grupo (g), outros (o) e todos (a)
** +-= -> Adiciona (+), retira (-), define (=) a permissão
** rwx -> leitura (read), escrita (write), acesso (execute), permissão a ser alterada
** Códigos octais podem ser usados:

| Tipo de permissão | rwx | Permissão |
| -- | -- | -- |
| 0 | 000 | Nenhuma permissão |
| 1 | 001 | Execução (--x) |
| 2 | 010 | Escrita (-w-) |
| 3 | 011 | Escrita e execução (-wx) |
| 4 | 100 | Leitura (r--) |
| 5 | 101 | Leitura e execução (r-x) |
| 6 | 110 | Leitura e escrita (rw-) |
| 7 | 111 | Leitura, escrita e execução (rwx) |
