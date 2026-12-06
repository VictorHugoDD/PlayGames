# 🎮 PlayGames - Loja Virtual de Games

Repositório oficial do projeto **PlayGames**, uma plataforma de e-commerce fictícia de jogos digitais desenvolvida principalmente em **Python**. 

Este projeto funciona como uma aplicação prática e integradora dos conhecimentos adquiridos na trilha de capacitação **BRISA / UFCA**, evoluindo conforme o avanço nos módulos do curso.

---

## 🚀 Roadmap de Desenvolvimento

* [x] **Fase 0:** Configuração inicial (repositório, licença, `.gitignore`, README)
* [ ] **Fase 1:** Escopo, MVP e modelagem (diagrama de classes e fluxogramas)
* [ ] **Fase 2:** Core em Python (domínio em POO e simulação de compra no terminal)
* [ ] **Fase 3:** Persistência (SQLite e repositórios)
* [ ] **Fase 4:** Aplicação Web (Flask, MVC, autenticação, carrinho, checkout e biblioteca)
* [ ] **Fase 5:** Requisitos e UI/UX (refinamento e protótipo no Figma)

---

## 🛠️ Tecnologias Previstas

* **Linguagem Principal:** Python
* **Banco de Dados:** SQLite / SQLA
* **Design & Gestão:** Engenharia de Requisitos, UI/UX e metodologias ágeis

---

## 📌 Escopo do Projeto

### Visão Geral

O **PlayGames** é uma loja virtual fictícia de jogos digitais, inspirada em plataformas como a Steam. O usuário pode criar uma conta, explorar o catálogo, adicionar jogos ao carrinho, finalizar a compra com pagamento **simulado** e acessar sua biblioteca pessoal.

### Objetivos

* Aplicar Programação Orientada a Objetos em um projeto real e completo.
* Praticar arquitetura em camadas (MVC) com Python e Flask.
* Integrar, ao longo da trilha, banco de dados, requisitos, UI/UX, API, mobile e IA.
* Construir um projeto de portfólio com documentação e histórico de commits.

### ✅ Dentro do Escopo (MVP)

**Usuário**
* [ ] Cadastro e login com senha protegida por hash
* [ ] Perfis de **Cliente**, **Distribuidor** e **Administrador**

**Catálogo**
* [ ] Listagem de jogos aprovados
* [ ] Busca por nome
* [ ] Filtro por categoria
* [ ] Página de detalhes do jogo

**Compra**
* [ ] Carrinho de compras (adicionar e remover jogos)
* [ ] Checkout com pagamento direto simulado (Pix e cartão)
* [ ] Histórico de pedidos

**Biblioteca**
* [ ] Lista dos jogos adquiridos pelo usuário

**Distribuidor**
* [ ] Cadastro, edição e remoção dos próprios jogos
* [ ] Envio do jogo para aprovação

**Administração**
* [ ] Aprovação ou rejeição de jogos
* [ ] Remoção de jogos e bloqueio de usuários
* [ ] Cadastro de categorias

### 🔜 Versão 2 (após o MVP)

* Lista de desejos (wishlist)
* Avaliações e comentários
* Cupons de desconto e promoções
* DLCs e pacotes de jogos
* Painel administrativo com relatórios de vendas
* API REST e aplicativo mobile
* Recomendações personalizadas e agente de suporte com IA

### ❌ Fora do Escopo

* Download ou execução real de jogos
* Processamento de pagamentos reais
* Armazenamento de dados reais de cartão ou documentos
* Funcionalidades sociais (amigos, chat, comunidades)
* Publicação em produção ou hospedagem comercial

### 📋 Regras de Negócio

1. Um jogo não pode ser adquirido duas vezes pela mesma conta.
2. O carrinho vazio não pode ser finalizado.
3. O preço de um jogo não pode ser negativo.
4. Apenas distribuidores cadastram jogos, e só podem editar os próprios.
5. Apenas administradores aprovam, rejeitam ou removem jogos e bloqueiam usuários.
6. Um jogo só aparece no catálogo se estiver aprovado e ativo.
7. Todo jogo precisa ter pelo menos uma categoria.
8. Um jogo só entra na biblioteca depois da aprovação do pagamento.
9. Senhas nunca são armazenadas em texto puro.
10. O pedido guarda o preço pago no momento da compra.

### 🧱 Principais Entidades

`Usuario` (`Cliente`, `Distribuidor`, `Administrador`) · `Jogo` · `Categoria` · `Carrinho` · `Pedido` · `ItemPedido` · `Pagamento` (`PagamentoPix`, `PagamentoCartao`) · `Biblioteca`

---

## 📚 Documentação

* [Diagrama de classes](https://github.com/VictorHugoDD/PlayGames/blob/main/docs/DIAGRAMACLASSES.md)
* [Fluxogramas](https://github.com/VictorHugoDD/PlayGames/blob/main/docs/FLUXOGRAMAS.md)

---

## ⚠️ Aviso

*Este é um projeto estritamente acadêmico e de portfólio. Todos os jogos, valores, imagens e transações exibidos são fictícios.*
