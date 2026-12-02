```mermaid
classDiagram
    class Compra {
        - id: int
        - metodo: MetodoPagamento
        - situacao: Situacao
        - itens: ArrayList~ItemVenda~
        + adicionarItem(p: Produto, qtd: int) void
        + atualizarItem(idItem: int, qtd: int) void
        + removerItem(idItem: int) void
        + calcularTotal() double
        + finalizarCompra() String
        + setMetodoPagamento(metodo: MetodoPagamento) void
    }

    class ItemVenda {
        - id: int
        - quantidade: int
        - valorUnitario: double
        - produto: Produto
        + calcularSubtotal() double
    }

    class Produto {
        - id: int
        - nome: String
        - valor: double
    }

    class Situacao {
        <<enumeration>>
        EM_ANALISE
        EFETIVADA
        SAIU_PARA_ENTREGA
        ENTREGUE
    }

    class Debitavel {
        <<interface>>
        + debitar(valor: double) String
    }

    class MetodoPagamento {
        <<abstract>>
        # descricao: String
        # codigo: String
        # taxaFixa: double
        # taxaPerc: double
        # diasFat: int
        + processarPagamento(valor: double)* String
        + calcularCustoProcessamento(valor: double)* double
        + calcularDataFaturamento(data: LocalDate) LocalDate
    }

    class CartaoCredito {
        - parcelas: int
        + processarPagamento(valor: double) String
        + calcularCustoProcessamento(valor: double) double
    }

    class CartaoDebito {
        + processarPagamento(valor: double) String
        + calcularCustoProcessamento(valor: double) double
        + debitar(valor: double) String
    }

    class Pix {
        - chavePix: String
        + processarPagamento(valor: double) String
        + calcularCustoProcessamento(valor: double) double
        + debitar(valor: double) String
    }

    Compra "1" *-- "1..*" ItemVenda
    ItemVenda "0..*" o-- "1" Produto
    Compra "0..*" --> "1" Situacao
    Compra "0..*" o-- "1" MetodoPagamento

    CartaoCredito --|> MetodoPagamento
    CartaoDebito --|> MetodoPagamento
    Pix --|> MetodoPagamento

    CartaoDebito ..|> Debitavel
    Pix ..|> Debitavel
```
