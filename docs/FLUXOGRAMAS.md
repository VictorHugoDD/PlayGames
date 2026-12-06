# Fluxogramas do Sistema

Nos fluxos detalhados (2 a 5), o nó "Fim" significa voltar ao menu que chamou o fluxo.

## 1. Fluxo geral (visão do programa inteiro)

```mermaid
flowchart TD
    A(["Início"]) --> B["Menu inicial"]
    B --> C{"Escolha"}
    C -->|"Cadastrar"| D["Cadastro - fluxo 3"]
    C -->|"Entrar"| E["Login - fluxo 4"]
    C -->|"Ver catálogo"| F["Lista jogos aprovados e ativos"]
    C -->|"Sair"| Z(["Fim"])
    D --> B
    F --> B
    E --> G{"Login válido?"}
    G -->|"Não"| B
    G -->|"Sim"| H{"Perfil"}
    H -->|"Cliente"| M1["Menu do Cliente"]
    H -->|"Distribuidor"| M2["Menu do Distribuidor"]
    H -->|"Administrador"| M3["Menu do Administrador"]

    M1 --> C1{"Escolha do cliente"}
    C1 -->|"Buscar ou filtrar jogos"| A1["Busca por nome ou categoria e detalhes do jogo"]
    C1 -->|"Gerenciar carrinho"| A2["Adicionar, remover e ver o carrinho"]
    C1 -->|"Finalizar compra"| A3["Compra - fluxo 2"]
    C1 -->|"Biblioteca"| A4["Lista os jogos adquiridos"]
    C1 -->|"Pedidos"| A5["Mostra o histórico de pedidos"]
    C1 -->|"Sair da conta"| B
    A1 & A2 & A3 & A4 & A5 --> M1

    M2 --> C2{"Escolha do distribuidor"}
    C2 -->|"Cadastrar jogo"| B1["Cadastro de jogo - fluxo 5"]
    C2 -->|"Editar ou remover jogo"| B2["Altera ou remove um jogo próprio"]
    C2 -->|"Enviar para aprovação"| B3["Jogo RASCUNHO ou REJEITADO vira PENDENTE"]
    C2 -->|"Retirar saldo"| B4{"Saldo suficiente?"}
    C2 -->|"Sair da conta"| B
    B4 -->|"Não"| B5["Lança SaldoInsuficienteError"]
    B4 -->|"Sim"| B6["Debita o valor do saldo"]
    B1 & B2 & B3 & B5 & B6 --> M2

    M3 --> C3{"Escolha do administrador"}
    C3 -->|"Analisar jogos pendentes"| D1["Lista os jogos PENDENTES"]
    C3 -->|"Remover jogo"| D2["Remove um jogo do sistema"]
    C3 -->|"Bloquear usuário"| D3["Marca o usuário como bloqueado"]
    C3 -->|"Cadastrar categoria"| D4["Cria uma nova categoria"]
    C3 -->|"Sair da conta"| B
    D1 --> D5{"Decisão"}
    D5 -->|"Aprovar"| D6["Status vira APROVADO"]
    D5 -->|"Rejeitar"| D7["Status vira REJEITADO"]
    D2 & D3 & D4 & D6 & D7 --> M3
```

## 2. Compra

```mermaid
flowchart TD
    A(["Cliente abre o carrinho"]) --> B{"Carrinho vazio?"}
    B -->|Sim| C["Lança CarrinhoVazioError"]
    B -->|Não| D{"Algum jogo já está na biblioteca?"}
    D -->|Sim| E["Lança JogoJaAdquiridoError"]
    D -->|Não| F{"Todos os jogos estão aprovados e ativos?"}
    F -->|Não| G["Lança JogoIndisponivelError"]
    F -->|Sim| H["Cliente escolhe Pix ou cartão"]
    H --> I["Cria o Pedido PENDENTE com os ItemPedido pelo preço atual"]
    I --> J["Chama pagamento.processar()"]
    J --> K{"Pagamento aprovado?"}
    K -->|Não| L["Pedido vira CANCELADO"]
    L --> M["Lança PagamentoRecusadoError e mantém o carrinho"]
    K -->|Sim| N["Pedido vira CONCLUIDO"]
    N --> O["Adiciona os jogos à Biblioteca"]
    O --> P["Cada Distribuidor recebe a venda: receber_venda(valor)"]
    P --> Q["Esvazia o carrinho"]
    Q --> R[("Salva pedido, biblioteca e saldos no banco")]
    R --> S["Mostra a confirmação da compra"]
    C --> Z(["Fim"])
    E --> Z
    G --> Z
    M --> Z
    S --> Z
```

## 3. Cadastro

```mermaid
flowchart TD
    A(["Visitante abre a página de cadastro"]) --> B["Preenche nome, e-mail, data de nascimento, senha e tipo de conta (Cliente ou Distribuidor). O Distribuidor informa também o nome da empresa"]
    B --> C{"Dados válidos?"}
    C -->|Não| D["Mostra os erros de validação"]
    D --> B
    C -->|Sim| E{"E-mail já cadastrado?"}
    E -->|Sim| F["Mostra: e-mail já cadastrado"]
    F --> B
    E -->|Não| G["Gera o hash da senha"]
    G --> H{"Tipo de conta?"}
    H -->|Cliente| I["Cria Cliente com Carrinho e Biblioteca vazios"]
    H -->|Distribuidor| J["Cria Distribuidor com saldo zero"]
    I --> K[("Salva o usuário no banco")]
    J --> K
    K --> L["Redireciona para o login"]
    L --> M(["Fim"])
```

## 4. Login

```mermaid
flowchart TD
    A(["Usuário abre a página de login"]) --> B["Informa e-mail e senha"]
    B --> C{"Existe usuário com esse e-mail?"}
    C -->|Não| D["Mostra: e-mail ou senha inválidos"]
    D --> B
    C -->|Sim| E{"Conta bloqueada?"}
    E -->|Sim| F["Mostra: conta bloqueada"]
    E -->|Não| G{"A senha confere com o hash?"}
    G -->|Não| D
    G -->|Sim| H["Cria a session com o id do usuário"]
    H --> I{"Perfil?"}
    I -->|Cliente| J["Redireciona para o catálogo"]
    I -->|Distribuidor| K["Redireciona para o painel do distribuidor"]
    I -->|Administrador| L["Redireciona para o painel do administrador"]
    F --> M(["Fim"])
    J --> M
    K --> M
    L --> M
```

## 5. Cadastro e aprovação de jogo

```mermaid
flowchart TD
    A(["Usuário abre o cadastro de jogo"]) --> B{"É distribuidor?"}
    B -->|Não| C["Acesso negado"]
    B -->|Sim| D["Preenche título, descrição, preço, classificação, tamanho e categorias"]
    D --> E{"Preço maior ou igual a zero?"}
    E -->|Não| F["Lança PrecoInvalidoError"]
    F --> D
    E -->|Sim| G{"Tem pelo menos uma categoria?"}
    G -->|Não| H["Lança JogoSemCategoriaError"]
    H --> D
    G -->|Sim| I[("Salva o jogo como RASCUNHO")]
    I --> J{"Enviar para aprovação?"}
    J -->|Não| K["Continua como rascunho e pode ser editado"]
    J -->|Sim| L["Status vira PENDENTE"]
    L --> M["Administrador analisa o jogo"]
    M --> N{"Decisão do administrador"}
    N -->|Aprovar| O["Status vira APROVADO"]
    N -->|Rejeitar| P["Status vira REJEITADO"]
    P --> Q["Distribuidor corrige e reenvia"]
    Q --> L
    O --> R{"Jogo está ativo?"}
    R -->|Sim| S["Aparece no catálogo"]
    R -->|Não| T["Fica fora do catálogo até ser reativado"]
    C --> Z(["Fim"])
    K --> Z
    S --> Z
    T --> Z
```