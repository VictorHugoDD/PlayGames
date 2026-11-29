
# Diagrama de Classes do Sistema

```mermaid
classDiagram
    class Usuario{
        <<abstract>>
        -int id
        +String nome
        -String email
        -Date data_nascimento
        -String senha_hash

        +perfil() string
        +fazer_login(senha) bool
        +atualizar_perfil() void
        +ver_perfil() void
        +recuperar_senha() void
        +calcular_idade() int

    }

    class Cliente{
        -float saldo
        -Carrinho carrinho
        +perfil() string
        +inserir_saldo(saldo) void
        +realizar_compra() bool
    }

     class Distribuidor{
        -String nome_empresa
        -float saldo
        -List~Jogo~ jogos_publicados
        +perfil() string
        +publicar_jogo(jogo) void
        +retirar_saldo(saldo) void
    }

    
     class Administrador{
        +perfil() string
        +aprovar_jogo(jogo) void
        +remover_jogo(jogo) void
        +bloquear_usuario(usuario) void
    }

    class Jogo{
        -int id
        -String titulo
        +float preco
        +StatusJogo status
        -String descricao
        +int classificacao_indicativa
        +float tam_mb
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
        PENDENTE
        APROVADO
        REJEITADO
        DISPONIVEL
        INDISPONIVEL

    }

    class Carrinho {
        -List~Jogos~itens
        +adicionar(jogo) void
        +remover(jogo) void
        +total() float
        +esvaziar() void


    }






    %% Heranças de Usuário
    Usuario <|-- Cliente
    Usuario <|-- Distribuidor
    Usuario <|-- Administrador

    %% Relacionamentos entre as classes
    Jogo "*" --> "1..*" Categoria : possui
    Jogo --> StatusJogo : possui
    Distribuidor "1" --> "*" Jogo : publica
    Cliente "1" *-- "1" Carrinho : possui
    Carrinho "1" o-- "*" Jogo
```