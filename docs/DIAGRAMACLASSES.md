## Diagrama de Classes

--

# Diagrama de Classes do Sistema

```mermaid
classDiagram
    class Usuario{
        <<abstract>>
        -int id
        +String nome
        -String email
        -int idade
        -Data data_nascimento
        -String senha_hash

        +fazer_login(senha_hash) bool
        +atualizar_perfil() void
        +ver_perfil() void
        +recuperar_senha() void
        +calcular_idade() int

    }

    class Cliente{
        -float dinheiro
        +inserir_dinheiro(dinheiro) void
        +realizar_compra() bool
    }

     class Distribuidor{
        +String nome_empresa
        -float dinheiro
        +publicar_jogo(Jogo) void
        +retirar_dinheiro(dinheiro) void
    }

    
     class Administrador{
        +aprovarJogo(jogo) void
        +removerJogo(jogo) void
        +bloquearUsuario(usuario) void
    }

    Usuario <|-- Cliente
    Usuario <|-- Distribuidor
    Usuario <|-- Administrador
```