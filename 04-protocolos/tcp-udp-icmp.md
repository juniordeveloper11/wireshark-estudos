# TCP, UDP e ICMP

Estes protocolos aparecem com frequência em atividades de diagnóstico e análise de redes.

## TCP

TCP é um protocolo de transporte orientado à conexão. Ele oferece mecanismos para organizar a entrega dos dados e detectar perdas.

Filtro:

```
tcp
```

## UDP

UDP é um protocolo de transporte sem estabelecimento de conexão. É utilizado por aplicações que podem priorizar simplicidade ou baixa latência.

Filtro:

```
udp
```

## ICMP

ICMP é utilizado para mensagens de controle e diagnóstico de rede. O comando ping normalmente utiliza ICMP em redes IPv4.

Filtro:

```
icmp
```

## Atividade de observação

Em uma captura própria, aplique cada filtro separadamente e registre quais pacotes aparecem. A ausência de pacotes pode simplesmente significar que aquele tráfego não ocorreu durante a captura.
