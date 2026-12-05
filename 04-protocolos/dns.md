# Análise de DNS

DNS (Domain Name System) é o sistema que permite consultar informações associadas a nomes de domínio.

## O que observar no Wireshark

- Consultas DNS.
- Respostas DNS.
- Nome consultado.
- Tipo de registro solicitado, quando disponível.
- Tempo entre consulta e resposta.

## Filtro de exibição

```
dns
```

## Atividade

1. Inicie uma captura na sua própria máquina.
2. Faça uma consulta de nome usando uma ferramenta do sistema.
3. Aplique o filtro `dns`.
4. Identifique uma consulta e sua resposta, se estiverem visíveis.

## Anotações

- Nome consultado:
- A consulta recebeu resposta?
- Qual informação consegui identificar?

Observação: DNS criptografado, cache local e outras configurações podem alterar o que aparece na captura.
