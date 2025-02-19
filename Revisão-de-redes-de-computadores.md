Vídeos breves para ter um panorama geral sobre a história da internet e protocolo IP:

* [History of the Internet](https://www.youtube.com/watch?v=9hIQjrMHTv4&ab_channel=picolsigns)

* [Como funciona a Internet? Parte 1: O protocolo IP](https://www.youtube.com/watch?v=HNQD0qJ0TC4&list=PLQq8-9yVHyOYMFAc9v7Yb_cqmNMksEdrk&index=2&ab_channel=NICbrvideos)

## Endereçamento e roteamento
Faixas de IPv4 e IPv6 colocados lado a lado e um breve resumo do alcance dessas faixas:
| Faixa          | IPv4                       | IPv6      | Alcance |
| -------------- |--------------------------- | --------- | ------------------------------- |
| Loopback       | 127.0.0.0/8                | ::1/128   | Não saia do próprio equipamento |
| Link local     | 169.254.0.0/16             | FE80::/64 | Dentro da própria rede, não sofre roteamento |
| Multicast      | 224.0.0.0/4                | FF00::/8  | Salvo exceções, também não sofre roteamento|
| ULA/site local | 10.0.0.0/8                 | FC00::/7  | Pode sofrer roteamento dentro do seu sistema, intra-AS |
| ULA/site local | 172.16.0.0/12              | FC00::/7  | Pode sofrer roteamento dentro do seu sistema, intra-AS |
| ULA/site local | 192.168.0.0/16             | FC00::/7  | Pode sofrer roteamento dentro do seu sistema, intra-AS |
| Global         | Resto das classes A, B e C | 2000::/3  | Intet-AS, conexão com internet |

### Máscara de rede
Em resumo, a máscara de rede define o "tamanho" da rede para hosts.
Exemplo para o IPv4:
| Classe | Bits iniciais | Início | Fim | Máscara de sub-rede padrão | Notação CIDR |
| -- | -- | -- | -- | -- | -- |
| C | 110 | 192.0.0.1 | 223.255.255.254 | 255.255.255.0 | /24 | 

* Neste vídeo é possível ter uma explicação mais detalhada: [O que são a máscara de rede e sub-rede](https://www.youtube.com/watch?v=Tox1UY29sJU&t=2s&pp=ygUXbcOhc2NhcmEgZGUgcmVkZSByZXN1bW8%3D)

## TCP/UDP: Comunicação local via netcat
* Noções básicas do Netcat

| Comando | Descrição |
| -- | -- |
| nc [options] [host] [port] | como padrão, este comando realizará um escaneamento de porta |
| nc -l [host] [port] | aciona um ouvinte na porta especificada |

* Sinalizadores de comandos do Netcat

| Comando | Descrição |
| -- | -- |
| nc -4 | usa apenas IPv4 |
| nc -6 | usa IPv6 |
| nc -u | usa UDP em vez de TCP |
| nc -k -l | continua ouvindo após a desconexão |
| nc -n | ignora pesquisas de DNS |
| nc -v | oferece saída detalhada |

* Mais comandos podem ser encontrados aqui: [Como usar o Netcat: exemplos e lista de comandos](https://www.varonis.com/pt-br/blog/netcat-commands)
---
* Caso haja necessidade, é recomendável assistir ao vídeo feito pelo professor Ederson, inclui também exemplo de utilização do netcat: [Fundamentos de Internet: IPv4 e IPv6](https://youtu.be/Kn5ZPOgdQsQ?list=PLje9mMro7hT178mxbXcfcnfhbJCufl3Kd&t=439)

## DNS
Recomendação de leituras:
* [O que significa DNS e como a internet funciona | Cloudflare](https://www.cloudflare.com/pt-br/learning/dns/what-is-dns/)
* [DNS Explained. Hierarchy and Architecture](https://dev.to/blake/dns-explained-hierarchy-and-architecture-18pj)
* [Root Server Technical Operations Association](https://root-servers.org/)

Para aprofundar um pouco mais, é possível assistir ao vídeo do professor Ederson [Fundamentos de Internet: domínios e registros DNS](https://www.youtube.com/watch?v=uNrZFsXNQJc&list=PLje9mMro7hT178mxbXcfcnfhbJCufl3Kd&index=5&t=2s&ab_channel=EdersonTorresini)

---
Para os que amam se aventurar na grande Rede das Redes, a leitura do livro [High Performance Browser Networking (O'Reilly)](https://hpbn.co/): capítulos 1, 2, 3, 4, 5, 6 e 7 é recomendada.