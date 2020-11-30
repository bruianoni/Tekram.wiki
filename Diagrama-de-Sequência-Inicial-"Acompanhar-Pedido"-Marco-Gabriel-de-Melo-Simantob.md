**Diagrama de Sequencia Inicial**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/hDhLxfF/Screenshot-8.jpg" alt="Screenshot-8" border="0"></a>

**Passo a Passo**

1. Sistema informa ao comprador e vendedor que o pagamento foi aprovado: PagamentoAprovado(idPedido,ValorProduto).
2. Vendedor confirma que enviou o produto: EnviaProduto(idProduto).
3. Sistema envia código de rastreio do pedido para o vendedor e o comprador: GeraCodigoRastreio(idProduto, idTransportador).
4. Caso o comprador ou o vendedor queira consultar o status do pedido: AcompanharPedido(idPedido).
5. Sistema retorna o status do pedidos: StatusPedido(idPedido).
6. Comprador confirma o recebimento do produto: RecebeProduto(idPedido). 
6. Sistema envia o dinheiro ao vendedor: PagaVendedor(ValorProduto).

**Diagrama de Classes de Projeto**

<a href="https://ibb.co/xqDjQXc"><img src="https://i.ibb.co/ZzV8CGw/Main.png" alt="Main" border="0"></a>