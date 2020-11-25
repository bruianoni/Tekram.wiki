**DIAGRAMA DE SEQUÊNCIA - _"REALIZAR COMPRA"_**

<a href="https://ibb.co/85Jmd8Y"><img src="https://i.ibb.co/6P2y1sX/Diagrama-Sequencia-Inicial-1.png" alt="Diagrama-Sequencia-Inicial-1" border="0"></a>

Dicionário:
1. O comprador seleciona o produto - _SelecionaProduto(idProduto, quantidade)_
2. O comprador adiciona esse produto no carrinho - _AdcionaProduto(idProduto, quantidade)_
3. O comprador finaliza o pedido - _FinalizaPedido(idPedido)_
4. O sistema solicita os dados pessoais ao comprador - _SolicitaDados(email, endereco, nome)_
5. O comprador fornece os dados pessoais - _ForneceDados(email, endereco, nome)_
6. O sistema solicita os a forma e os dados de pagamento - _SolicitaPagamento(FormaPagamento, DadosPagamento)_
7. O comprador realiza o pagamento do pedido - _RealizaPagamento(FormadePagamento, DadosPagamento)_
8. O sistema gera um número do pedido - _GeraNumeroPedido(idPedido)_
9. O sistema atualiza o status do pedido para "Aguardando Pagamento" - _StatusPedido(idPedido)_