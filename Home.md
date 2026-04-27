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
    participant Ctrl as Controlador
    participant DB as Banco de Dados
    participant Oper as Operadora Cartão


    U->>App: Informa número de celular
    App->>Ctrl: solicitarCodigoSMS(celular)
    Ctrl-->>U: Envia SMS via Gateway
    U->>App: Insere código recebido
    App->>Ctrl: validarCodigo(codigo)
    Ctrl-->>App: Token de Acesso (Sucesso)


    U->>App: Seleciona Plano de Assinatura
    App->>Ctrl: buscarItensDisponiveis(plano)
    Ctrl->>DB: listarProdutosSazonais()
    DB-->>Ctrl: Lista de Frutas/Legumes
    Ctrl-->>App: Exibe Catálogo
    
    rect rgb(245, 245, 245)
    Note right of U: Seleção de Frutas e Legumes
    U->>App: Seleciona itens e quantidades
    App->>Ctrl: atualizarCestaTemporaria(itens)
    end

    U->>App: Informa Endereço de Entrega
    App->>Ctrl: registrarPedido(endereco)
    Ctrl->>DB: mudarStatus("Aguardando Aprovação")
    
    U->>App: Insere dados do Cartão
    App->>Ctrl: processarPagamento(dadosCartao)
    Ctrl->>Oper: autorizarTransacao(valor)
    Oper-->>Ctrl: Pagamento Aprovado
    
    Ctrl->>DB: atualizarStatus("Aprovado")
    Ctrl->>Ctrl: gerarProtocolo()
    Ctrl-->>App: Exibe Sucesso e Protocolo 
```
---

## 3. Diagrama de Classes de Projeto (Visão Estática)
Diferente do diagrama de domínio, esta modelagem detalha a estrutura de objetos com seus respectivos atributos (privados `-`) e métodos (públicos `+`), garantindo a implementação da lógica de negócio.

```mermaid
classDiagram
    class Assinante {
        -String celular
        -String email
        +solicitarCodigoSMS()
        +validarCodigo(String codigo)
        +vincularEndereco(Endereco end)
    }

    class Endereco {
        -String logradouro
        -String numero
        -String cep
        -String bairro
        -String cidade
    }

    class Plano {
        -String nomePlano
        -double valorMensal
        -int limiteItens
        +consultarRegras()
    }

    class CestaSemanal {
        -Date dataReferencia
        -String statusCompra
        -double valorTotal
        +adicionarProduto(Produto p, int qtd)
        +confirmarCesta()
    }

    class Produto {
        -String nome
        -String categoria
        -double precoUnid
        +verificarEstoque()
    }

    class Assinatura {
        -String idProtocolo
        -Date dataInicio
        -String statusAssinatura
        +gerarProtocolo()
        +ativarAssinatura()
    }

    class Pagamento {
        -String numeroCartao
        -String nomeTitular
        -String validade
        -String cvv
        -String statusPagamento
        +validarPagamento()
        +emitirComprovante()
    }

    class ControladorAssinatura {
        +buscarItensDisponiveis(plano)
        +processarPedido(cesta, pagamento)
        +validarItensCesta()
    }

    Assinante "1" -- "1..*" Endereco : possui
    Assinante "1" -- "0..*" Assinatura : mantém
    Assinatura "1" -- "1" Plano : baseada em
    Assinatura "1" -- "0..*" CestaSemanal : gera
    CestaSemanal "*" -- "1..*" Produto : contém
    CestaSemanal "1" -- "1" Pagamento : vincula
    ControladorAssinatura ..> Assinatura : gerencia