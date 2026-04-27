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
    participant Ctrl as ControladorAssinatura
    participant Pag as ServicoPagamento
    participant Assin as Assinatura
    database DB as Banco de Dados

    Note over U, DB: Cenário: Finalização de Assinatura e Pagamento

    U->>App: Clica em [Finalizar Assinatura]
    App->>Ctrl: processarPedido(cesta, pagamento, endereco)
    
    Ctrl->>Pag: validarPagamento(dadosCartao, valor)
    Pag-->>Ctrl: Pagamento Aprovado
    
    Note right of Ctrl: Criando o contrato (Correção N1)
    Ctrl->>Assin: criarAssinatura(clienteID, planoID, cestaID)
    Assin->>DB: salvarNovoRegistro()
    DB-->>Assin: ID_Protocolo_Gerado
    Assin-->>Ctrl: Protocolo: #2026-XYZ
    
    Ctrl-->>App: confirmarSucesso(protocolo)
    App-->>U: Exibe Tela de Confirmação ✅