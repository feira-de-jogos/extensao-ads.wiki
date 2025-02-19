# Revisão de redes de computadores

## Breve vídeo (em inglês) sobre a história da internet: [History of the Internet](https://www.youtube.com/watch?v=9hIQjrMHTv4&ab_channel=picolsigns)
## Protocolo IP: [Como funciona a Internet? Parte 1: O protocolo IP](https://www.youtube.com/watch?v=HNQD0qJ0TC4&list=PLQq8-9yVHyOYMFAc9v7Yb_cqmNMksEdrk&index=2&ab_channel=NICbrvideos)

### Panorama geral sobre IP:

## Endereçamento
|Faixa           |IPv4                        | IPv6      | Comentário|
| -------------- |--------------------------- | --------- | ------------------------------- |
| Loopback       | 127.0.0.0/8                | ::1/128   | Não saia do próprio equipamento |
| Link local     | 169.254.0.0/16             | FE80::/64 | Dentro da própria rede, não sofre roteamento |
| Multicast      | 224.0.0.0/4                | FF00::/8  | Salvo exceções, também não sofre roteamento|
| ULA/site local | 10.0.0.0/8                 | FC00::/7  ||
| ULA/site local | 172.16.0.0/12              | FC00::/7  ||
| ULA/site local | 192.168.0.0/16             | FC00::/7  ||
| Global         | Resto das classes A, B e C | 2000::/3  ||

- ipv6 e ipv4: [Fundamentos de Internet: IPv4 e IPv6](https://www.youtube.com/watch?v=Kn5ZPOgdQsQ&list=PLje9mMro7hT178mxbXcfcnfhbJCufl3Kd&index=3&ab_channel=EdersonTorresini)


- Roteamento
- exemplo comunicação local via netcat (TCP ou UDP)
- etc

## DNS
- Leitura importante sobre DNS: [O que significa DNS e como a internet funciona | Cloudflare](https://www.cloudflare.com/pt-br/learning/dns/what-is-dns/)  - “O que é DNS?”, “Segurança de DNS”, “Tipos de Servidor de DNS”, “Registro DNS” (os principais são A, CNAME, NS e SOA)

- DNS root servers: [Root Server Technical Operations Association](https://root-servers.org/)

---
Leitura do livro [High Performance Browser Networking (O'Reilly)](https://hpbn.co/)  → Redes: capítulos 1, 2, 3, 4, 5, 6 e 7;