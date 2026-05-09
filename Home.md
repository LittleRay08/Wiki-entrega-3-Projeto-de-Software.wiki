# 🥬 Especificação do Design de Projeto - Assinar Serviço de Feira

## 👤 Integrante
* **Rayane Yumi** | RA: 10410892

---

## 1. Visão Geral da Entrega
Esta etapa detalha a modelagem dinâmica e estática do sistema, estabelecendo a correspondência direta entre o protótipo de telas e a arquitetura de software.

---

## 2. Diagrama de Sequência (Visão Dinâmica)

```mermaid
sequenceDiagram
    autonumber
    actor U as Assinante
    participant App as Interface (App)
    participant Ctrl as CtrlAssinarFeira
    participant DB as Banco de Dados
    participant Assin as Assinatura: Entidade
    participant Oper as Operadora: Ator Secundário

    U->>App: Informa celular
    App->>Ctrl: validarAcesso(celular)
    Ctrl-->>U: Envia SMS
    U->>App: Código SMS
    App->>Ctrl: confirmarCodigo(codigo)

    Note over App, DB: Seleção de Plano 
    App->>Ctrl: buscarPlanos()
    Ctrl->>DB: listarPlanosAtivos()
    DB-->>App: Lista Planos
    U->>App: Seleciona Plano
    App->>Ctrl: iniciarAssinatura(plano)
    Ctrl->>Assin: create(plano) %% PADRÃO CRIADOR

    rect rgb(240, 240, 240)
    Note right of U: Montagem da Cesta 
    loop Categorias (Frutas, Legumes, Verduras)
        App->>Ctrl: buscarProdutos(categoria)
        Ctrl->>DB: listarSazonais(categoria)
        DB-->>App: Itens Disponíveis
        U->>App: Escolhe Itens
        App->>Ctrl: adicionarItens(lista)
        Ctrl->>Assin: incluirNaCesta(lista) %% ESPECIALISTA
    end
    end

    Note over App, Oper: Pagamento e Protocolo 
    U->>App: Endereço e Cartão
    App->>Ctrl: finalizarAssinatura(end, cartao)
    Ctrl->>Assin: registrarEndereco(end)
    Ctrl->>Assin: mudarStatus("Aguardando Aprovação")
    Ctrl->>Oper: autorizarTransacao(valor) 
    Oper-->>Ctrl: Autorizado 
    
    Ctrl->>Assin: setStatus("Aprovado") 
    Assin->>Assin: gerarProtocolo() 
    Ctrl-->>App: Sucesso e Protocolo 
```
---

## 3. Diagrama de Classes de Projeto (Visão Estática)
Diferente do diagrama de domínio, esta modelagem detalha a estrutura de objetos com seus respectivos atributos (privados `-`) e métodos (públicos `+`), garantindo a implementação da lógica de negócio.

```mermaid
classDiagram
    class Assinante {
        -String celular
        -String email
        +vincularEndereco(Endereco end)
    }

    class Endereco {
        -String logradouro
        -String cep
    }

    class Plano {
        -String nomePlano
        -double valorMensal
        -int limiteItens
    }

    class CestaSemanal {
        -Date dataReferencia
        -String status
        +adicionarProduto(Produto p, int qtd)
        +validarRegrasPlano(Plano p) %% ESPECIALISTA: Ela valida a si mesma
        +calcularTotal() double
    }

    class Assinatura {
        -String idProtocolo
        -String status
        +gerarCesta() CestaSemanal %% CRIADOR: Assinatura cria a cesta
        +finalizarMes()
    }

    class Pagamento {
        -String status
        +autorizar(double valor) boolean
    }

    class ControladorAssinatura {
        %% INVENÇÃO PURA: Orquestra, mas não faz a lógica pesada
        +iniciarProcesso(celular)
        +confirmarEscolhas(listaProdutos)
        +executarPagamento(dadosCartao)
    }
    class Produto {
        -int idProduto
        -String nome
        -String categoria
        -double precoUnid
        -int estoqueDisponivel
        +verificarEstoque(int qtdDesejada) boolean
        +atualizarPreco(double novoPreco)
        +getDadosDeta lhados() String
    }

    Assinante "1" *-- "1..*" Endereco
    Assinante "1" --> "0..*" Assinatura
    Assinatura "1" o-- "1" Plano
    Assinatura "1" *-- "0..*" CestaSemanal
    CestaSemanal "*" --> "1..*" Produto
    CestaSemanal "1" -- "1" Pagamento
    ControladorAssinatura ..> Assinatura : orquestra
    ControladorAssinatura ..> Pagamento : solicita