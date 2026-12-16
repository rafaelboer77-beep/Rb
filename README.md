# Rb — Império Digital 2027

Landing page responsiva, estática, sem dependências e sem coleta de dados de pagamento. Abra `index.html` no navegador.

## Configuração antes de vender

No final de `index.html`, edite o objeto `CONFIG` com a URL HTTPS do checkout oficial, o link opcional de checkout com complemento (ou use order bump nativo da plataforma), URL da oferta adicional, contato real de suporte e política real de reembolso. Não inclua segredos ou credenciais. Configure entrega dos arquivos somente após confirmação do pagamento na plataforma.

## Telas

- `index.html`: página de vendas (R$ 27,90).
- `index.html#checkout`: prévia do pedido com complemento opcional de R$ 9,90, inicialmente desmarcado. Não processa pagamentos.
- `index.html#upsell`: oferta opcional de R$ 47,00.
- `index.html#obrigado`: orientações de acesso; não confirma pagamento.

## Publicação

No GitHub, abra Settings > Pages, selecione Deploy from a branch, branch main, pasta / (root), se a opção estiver disponível. Confira preço, links, suporte, política e acesso em uma compra de teste autorizada antes de divulgar. O site não automatiza checkout, entrega ou validação de pedidos.