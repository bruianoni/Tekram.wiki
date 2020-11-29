**DIAGRAMA DE SEQUÊNCIA INICIAL - _"REALIZAR COMPRA"_**

<a href="https://ibb.co/k2rGLjL"><img src="https://i.ibb.co/ZzwfQ5Q/Diagrama-Sequencia-Inicial-5.png" alt="Diagrama-Sequencia-Inicial-5" border="0"></a>

Dicionário:
1. O comprador seleciona o produto - _SelecionaProduto(idProduto, Quantidade)_
2. O comprador adiciona esse produto no carrinho - _AdcionaProduto(idProduto, Quantidade)_
3. O comprador finaliza o pedido - _FinalizaPedido(idPedido)_
4. O sistema solicita os dados pessoais ao comprador - _SolicitaDados(Nome, Email, Endereco)_
5. O comprador fornece os dados pessoais - _ForneceDados(Nome, Email, Endereco)_
6. O sistema solicita os a forma e os dados de pagamento - _SolicitaPagamento(FormaPagamento, DadosPagamento)_
7. O comprador realiza o pagamento do pedido - _RealizaPagamento(FormadePagamento, DadosPagamento)_
8. Sistema exibe mensagem ao comprador, mostrando o número do pedido - _SistemaExibeMensagem(idPedido)_
