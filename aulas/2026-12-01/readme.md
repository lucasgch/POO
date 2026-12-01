```mermaid
classDiagram
    
    class Compra {
        - id: int
        - metodo: MetodoPagamento
        - situacao: Situacao
        - produtos: ArrayList<Produto>
        + adicionarProduto()
        + removerProduto()
    }
 
    class Produto {
        - id: int
        - nome: String
        - valor: double
    }
 
    class Situacao {
    <<enumeration>>
    emAnalise
    efetivada
    saiuParaEntrega
    entregue
 }
 
 class MetodoPagamento {
     <<abstract>>
     - descricao: String
     - codigo: String
     - taxaFixa: double
     - taxaPerc: double
     - diasFat: int
     + debitar(): String
 }
 
 class CartaoCredito {
 }

class CartaoDebito {
}

class Pix {    
}

Compra "0..*"--"1" Produto
Compra "1"--"1" Situacao
Compra "1"--"1" MetodoPagamento

CartaoCredito --|> MetodoPagamento
CartaoDebito --|> MetodoPagamento
Pix --|> MetodoPagamento
```