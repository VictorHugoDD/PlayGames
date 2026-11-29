
# Diagrama de Classes do Sistema

```mermaid
classDiagram
    class Usuario {
        <<abstract>>
        -int id
        -String nome
        -String email
        -Date data_nascimento
        -String senha_hash
        -bool bloqueado

        +perfil()* String
        +fazer_login(senha) bool
        +atualizar_perfil() void
        +ver_perfil() void
        +recuperar_senha() void
        +calcular_idade() int
    }

    class Cliente {
        -Carrinho carrinho
        -List~Pedido~ pedidos
        -Biblioteca biblioteca
        +perfil() String
        +realizar_compra(pagamento) bool
    }

    class Distribuidor {
        -String nome_empresa
        -float saldo
        -List~Jogo~ jogos_publicados
        +perfil() String
        +publicar_jogo(jogo) void
        +enviar_para_aprovacao(jogo) void
        +receber_venda(valor) void
        +retirar_saldo(valor) void
    }

    
    class Administrador {
        +perfil() String
        +aprovar_jogo(jogo) void
        +rejeitar_jogo(jogo) void
        +remover_jogo(jogo) void
        +bloquear_usuario(usuario) void
    }

    class Jogo {
        -int id
        -String titulo
        -String descricao
        -float preco
        -StatusJogo status
        -bool ativo
        -int classificacao_indicativa
        -float tam_mb
        -Distribuidor distribuidor
        -List~Categoria~ categorias
        +exibir_detalhes() void
        +adicionar_categoria(categoria) void
        +remover_categoria(categoria) void
    }

    class Categoria{
        -int id
        -String nome

    }

    class StatusJogo {
        <<enumeration>>
        RASCUNHO
        PENDENTE
        APROVADO
        REJEITADO
    }

    class Carrinho {
        -List~Jogo~ itens
        +adicionar(jogo) void
        +remover(jogo) void
        +total() float
        +esvaziar() void
    }

    class ItemPedido {
        -float preco_unitario
    }

    class Pedido {
        -int id
        -Date data
        -StatusPedido status
        -Cliente cliente
        -List~ItemPedido~ itens
        -Pagamento pagamento
        +calcular_total() float
        +cancelar_pedido() void
        +exibir_detalhes() void
        +finalizar_pedido(pagamento) void
    }

    class StatusPedido {
        <<enumeration>>
        PENDENTE
        CONCLUIDO
        CANCELADO
    }

    class Biblioteca{
        -List~Jogo~ jogos
        +adicionar_jogo(jogo) void
        +possui(jogo) bool

    }

    class Pagamento {
        <<abstract>>
        #float valor
        +processar()* bool
    }

    class PagamentoPix {
        +processar() bool

    }
    class PagamentoCartao {
        +processar() bool

    }



    %% Heranças de Usuário
    Usuario <|-- Cliente
    Usuario <|-- Distribuidor
    Usuario <|-- Administrador

    %% Polimorfismo de Pagamento
    Pagamento <|-- PagamentoPix
    Pagamento <|-- PagamentoCartao

    %% Relacionamentos principais
    Jogo "*" --> "1..*" Categoria : possui
    Jogo --> StatusJogo : status
    Distribuidor "1" --> "*" Jogo : publica

    Cliente "1" *-- "1" Carrinho : possui
    Cliente "1" *-- "1" Biblioteca : possui
    Cliente "1" --> "*" Pedido : realiza

    Carrinho "1" o-- "*" Jogo : contem
    Biblioteca "1" o-- "*" Jogo : contem

    Pedido "1" *-- "1..*" ItemPedido : contem
    ItemPedido "*" --> "1" Jogo : refere-se a
    Pedido --> StatusPedido : status
    Pedido "1" --> "1" Pagamento : utiliza
```