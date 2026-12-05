# Laboratório 01 — Observar uma consulta DNS

**Nível:** iniciante

**Objetivo:** reconhecer uma consulta DNS e observar os campos básicos no Wireshark.

## Requisitos

- Wireshark instalado.
- Computador próprio.
- Conexão de rede disponível.

## Etapa 1 — Iniciar captura

Abra o Wireshark e selecione a interface de rede utilizada pelo seu computador. Inicie a captura.

## Etapa 2 — Gerar uma consulta

Em um terminal, execute:

```bash
getent hosts example.com
```

O sistema pode usar cache ou outro mecanismo de resolução. Se não aparecer uma consulta na captura, isso não significa necessariamente que exista um problema.

## Etapa 3 — Aplicar filtro

Na barra de filtros de exibição, digite:

```
dns
```

## Etapa 4 — Observar

Se houver pacotes DNS, selecione um e examine os detalhes apresentados. Procure identificar se é uma consulta ou resposta e qual nome aparece.

## Etapa 5 — Encerrar e registrar

Pare a captura e anote:

- Interface utilizada:
- Apareceram pacotes DNS?
- Nome observado:
- Foi possível identificar consulta e resposta?
- O que aprendi?

## Cuidados

Realize a atividade somente no seu computador ou em rede autorizada. Não publique capturas sem verificar se contêm informações privadas.
