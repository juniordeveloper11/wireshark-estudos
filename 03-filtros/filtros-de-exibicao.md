# Filtros de exibição

Filtros de exibição ajudam a localizar pacotes específicos dentro de uma captura já realizada. Eles não apagam os demais pacotes do arquivo.

## Exemplos básicos

| Filtro | O que exibe |
|---|---|
| `dns` | Pacotes DNS |
| `tcp` | Pacotes TCP |
| `udp` | Pacotes UDP |
| `icmp` | Pacotes ICMP |
| `http` | Pacotes identificados como HTTP |
| `ip.addr == 192.168.1.10` | Pacotes relacionados ao IP informado |
| `tcp.port == 443` | Pacotes TCP associados à porta 443 |

Substitua o endereço de exemplo pelo endereço do seu próprio laboratório, quando necessário.

## Como praticar

1. Abra uma captura feita no seu ambiente.
2. Digite `dns` na barra de filtros.
3. Observe os resultados.
4. Troque o filtro para `tcp` e depois `udp`.
5. Limpe o filtro para voltar a visualizar todos os pacotes.

## Atenção

Filtros de exibição não são a mesma coisa que filtros de captura. Consulte a documentação oficial para conhecer a sintaxe completa.
