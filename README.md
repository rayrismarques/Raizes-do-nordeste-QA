# QA Testes Backend  - Raízes do Nordeste

Este repositório contém os testes de API e performance (back-end) desenvolvidos para a validação de qualidade do aplicativo móvel fictício "Raízes do Nordeste".

Os testes foram construídos simulando o servidor com **Mockoon** e validados com **Apache JMeter**.

## Cenários Testados

1. **Checkout de Item Disponível (Caminho Feliz):** Valida se um pedido com itens em estoque é processado com sucesso (HTTP 201).
2. **Bloqueio de Item Indisponível (Regra de Negócio):** Valida se o backend barra o checkout caso haja um item esgotado no carrinho, retornando o erro HTTP 409 (`ITEM_UNAVAILABLE`).
3. **Teste de Carga (Performance):** Valida a estabilidade do sistema com 500 usuários simultâneos realizando checkout (SLA: P90 ≤ 2s e 0% de erros).

##  Como executar os testes?
Consulte o arquivo [Como Executar](docs/como-executar.md) para instruções passo a passo de como configurar as ferramentas e rodar os testes.

> Written with [StackEdit](https://stackedit.io/).
