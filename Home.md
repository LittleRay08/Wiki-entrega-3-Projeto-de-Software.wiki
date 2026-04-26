Welcome to the Wiki-entrega-3-Projeto-de-Software wiki!
# 🥬 Especificação do Design de Projeto - Assinar Serviço de Feira

## 👤 Integrante
* **Rayane Yumi** | RA: 10410892

---

## 1. Visão Geral da Entrega
Esta etapa detalha a modelagem dinâmica e estática do sistema, estabelecendo a correspondência direta entre o protótipo de telas (Entrega 1) e a arquitetura de software. Foram corrigidas as lacunas de modelagem identificadas anteriormente, incluindo agora a gestão de assinaturas e o controle de itens por catálogo.

---

## 2. Diagrama de Sequência (Visão Dinâmica)
O diagrama abaixo representa o fluxo de mensagens entre os objetos para o cenário principal: **Realizar Assinatura e Pagamento**. Ele demonstra a interação desde a interface (UI) até a persistência dos dados e geração do protocolo.

### 🔄 Fluxo de Mensagens Principal:
1. O usuário submete os dados de pagamento pela **TelaPagamento**.
2. O **ControladorAssinatura** valida os itens selecionados na **Cesta**.
3. O objeto **Pagamento** processa a transação via API externa (Cartão/PIX).
4. Após confirmação, a **Assinatura** é ativada e o **Protocolo** é gerado.

![COLE AQUI A IMAGEM DO SEU DIAGRAMA DE SEQUÊNCIA]

---

## 3. Diagrama de Classes de Projeto (Visão Estática)
Diferente do diagrama de domínio, o **Diagrama de Classes de Projeto** inclui métodos (comportamentos), tipos de dados específicos e a visibilidade dos membros, preparando o sistema para a implementação.

### 🛠️ Principais Métodos e Responsabilidades:
| Classe | Métodos Principais (Operações) |
| :--- | :--- |
| **ControladorAssinatura** | `+ criarNovaAssinatura()`, `+ validarItensCesta()` |
| **CestaSemanal** | `+ adicionarItem(Produto, qtd)`, `+ calcularTotalCesta()` |
| **Pagamento** | `+ processarPagamento()`, `+ gerarProtocoloConfirmacao()` |
| **Assinante** | `+ autenticarSMS(codigo)`, `+ vincularEndereco(Endereco)` |

![COLE AQUI A IMAGEM DO SEU DIAGRAMA DE CLASSES DE PROJETO]

---

## 4. Correspondência com o Protótipo
Para garantir a rastreabilidade do projeto, a modelagem acima reflete as 8 telas apresentadas no Storyboard:
* **Telas 1 e 2 (Auth):** Representadas pelas classes `Assinante` e métodos de validação.
* **Telas 3 a 6 (Seleção):** Mapeadas para as classes `Catalogo`, `Produto` e `ItemCesta`.
* **Telas 7 e 8 (Fechamento):** Implementadas através das classes `CestaSemanal`, `Pagamento` e `Assinatura`.

---

**Nota:** Documentação atualizada conforme feedbacks das etapas N1, garantindo a inclusão das classes de domínio anteriormente ausentes.