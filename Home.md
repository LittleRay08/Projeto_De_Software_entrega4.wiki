# 🍱 Entrega 4 — Implementação do Caso de Uso "Assinar Plano de Marmitas"

Implementação em **Java** do cenário **"Assinar Plano de Marmitas"** da plataforma
*Minha Refeição*, traduzindo os modelos de projeto (Diagrama de Sequência e Diagrama
de Classes de Projeto) em código, com persistência em arquivo **CSV**.

> **Integrante:** Rayane Yumi — RA: 10410892.      
> **Link do video:** [Projeto de Software](https://youtu.be/cQt-zx9LGRs?si=wxYkL4zkef0qKxwb)

---

## 1. Objetivo da entrega

Traduzir o **modelo dinâmico** (Diagrama de Sequência UML) em uma implementação
prática em Java, garantindo a **correspondência direta** entre o comportamento
modelado e o código produzido. A implementação cobre as três camadas exigidas:

- **Objetos de fronteira (Boundary)** — a interface com o usuário;
- **Objetos de controle (Control)** — a orquestração do fluxo;
- **Objetos de entidade (Entity)** — o domínio do problema;

além de **persistência de dados em arquivo CSV**.

---

## 2. Arquitetura em camadas

O código está organizado em pacotes que espelham os estereótipos do diagrama de
classes de projeto:

```
ATOR (Assinante)
   │  digita no terminal
   ▼
┌─────────────────────────────┐
│  BOUNDARY (Fronteira)        │  TelaAssinatura
│                              │  GatewayOperadoraCartao (ator secundário)
└──────────────┬──────────────┘
               │ chama métodos do controlador
               ▼
┌─────────────────────────────┐
│  CONTROL (Controle)          │  AssinaturaController
│                              │  PedidoProcessador
│                              │  PagamentoProcessador
└──────────────┬──────────────┘
               │ cria/usa objetos de domínio
               ▼
┌─────────────────────────────┐
│  ENTITY (Domínio)            │  Assinante, Assinatura, PlanoAssinatura,
│                              │  Pedido, ItemPedido, ItemCardapio,
│                              │  EnderecoEntrega, PreferenciaAlimentar,
│                              │  Pagamento, CartaoCredito
└──────────────┬──────────────┘
               │ busca/grava via
               ▼
┌─────────────────────────────┐
│  COLLECTION (Persistência)   │  PlanoCollection, CardapioCollection,
│  arquivos .csv               │  AssinaturaCollection
└─────────────────────────────┘
```

---

## 3. Estrutura do projeto

```
minha-refeicao-java/
├── dados/                       # Persistência em arquivos CSV
│   ├── planos.csv               # Planos disponíveis (entrada)
│   ├── cardapio.csv             # Cardápio da semana (entrada)
│   └── assinaturas.csv          # Assinaturas ativadas (saída, gravado pelo sistema)
├── src/
│   ├── Main.java                # Ponto de entrada (monta as camadas)
│   ├── boundary/
│   │   ├── TelaAssinatura.java
│   │   └── GatewayOperadoraCartao.java
│   ├── control/
│   │   ├── AssinaturaController.java
│   │   ├── PedidoProcessador.java
│   │   └── PagamentoProcessador.java
│   ├── entity/
│   │   ├── Assinante.java   Assinatura.java   PlanoAssinatura.java
│   │   ├── PreferenciaAlimentar.java   Pedido.java   ItemPedido.java
│   │   ├── ItemCardapio.java   EnderecoEntrega.java
│   │   ├── Pagamento.java   CartaoCredito.java
│   │   └── StatusAssinatura · StatusPedido · StatusPagamento · CategoriaItem (enums)
│   └── collection/
│       ├── PlanoCollection.java
│       ├── CardapioCollection.java
│       └── AssinaturaCollection.java
└── README.md
```

---

## 4. Como executar

Pré-requisito: **JDK 8 ou superior** (`java -version` para conferir).

A partir da pasta `minha-refeicao-java/`:

```bash
# 1. Compilar
javac -d out $(find src -name "*.java")

# 2. Executar
java -cp out Main
```

> No Windows (PowerShell), a compilação é:
> ```powershell
> javac -d out (Get-ChildItem -Recurse src -Filter *.java).FullName
> ```

> ⚠️ Execute a partir da pasta `minha-refeicao-java/`, pois os CSVs são
> referenciados pelo caminho relativo `dados/`.

---

## 5. Diagramas UML 

### 5.1 Diagrama de Sequência (visão dinâmica)

Mostra a resposta do sistema a cada estímulo do ator e a troca de mensagens entre os
objetos nas camadas Fronteira → Controle → Entidade/Coleção.

```mermaid
sequenceDiagram
    autonumber
    actor Ator as Assinante
    participant Tela as TelaAssinatura
    participant Ctrl as AssinaturaController
    participant Assinante as Assinante
    participant PlanoCol as PlanoCollection
    participant Assinatura as Assinatura
    participant Pref as PreferenciaAlimentar
    participant PedProc as PedidoProcessador
    participant Pedido as Pedido
    participant CardCol as CardapioCollection
    participant ItemPed as ItemPedido
    participant PagProc as PagamentoProcessador
    participant Pagamento as Pagamento
    participant Operadora as GatewayOperadoraCartao
    participant AssCol as AssinaturaCollection

    %% 1. Identificacao
    Ator->>Tela: informarCelular(numeroCelular)
    Tela->>Ctrl: identificarAssinante(numeroCelular)
    Ctrl->>Assinante: create Assinante(numeroCelular)
    Assinante-->>Ctrl: assinante
    Ctrl->>Assinante: enviarCodigoConfirmacao()
    Ctrl-->>Tela: solicitarConfirmacao()
    Tela-->>Ator: exibirCampoCodigo()

    Ator->>Tela: confirmarCodigo(codigoConfirmacao)
    Tela->>Ctrl: validarCodigo(codigoConfirmacao)
    Ctrl->>Assinante: validar(codigoConfirmacao)
    Assinante-->>Ctrl: valido
    Ctrl-->>Tela: exibirPlanosDisponiveis()

    %% 2. Escolha do plano
    Ator->>Tela: selecionarPlano(idPlano)
    Tela->>Ctrl: escolherPlano(idPlano)
    Ctrl->>PlanoCol: buscarPorId(idPlano)
    PlanoCol-->>Ctrl: plano
    Ctrl-->>Tela: exibirFormularioPreferencias()

    %% 3. Preferencias e endereco
    Ator->>Tela: informarPreferencias(tipos, endereco)
    Tela->>Ctrl: criarAssinatura(assinante, plano, tipos, endereco)
    Ctrl->>Assinatura: create Assinatura(assinante, plano)
    loop para cada preferencia
        Assinatura->>Pref: create PreferenciaAlimentar(tipo)
    end

    %% 4. Montagem do pedido
    Ctrl->>PedProc: gerarPedido(assinatura)
    PedProc->>Pedido: create Pedido(assinatura)
    PedProc->>CardCol: obterCardapioSemana(plano, tipos)
    CardCol-->>PedProc: itensCardapio
    loop para cada item do cardapio
        PedProc->>ItemPed: create ItemPedido(itemCardapio, quantidade)
        PedProc->>Pedido: adicionarItem(item)
    end
    PedProc->>Pedido: calcularValorTotal()
    Pedido-->>PedProc: valorTotal
    Ctrl-->>Tela: exibirResumoPagamento()

    %% 5. Pagamento
    Ator->>Tela: informarDadosCartao(dadosCartao)
    Tela->>Ctrl: efetuarPagamento(assinatura, dadosCartao)
    Ctrl->>PagProc: processarPagamento(assinatura, dadosCartao)
    PagProc->>Pagamento: create Pagamento(valor, cartao)
    PagProc->>Operadora: autorizar(cartao, valor)
    Operadora-->>PagProc: codigoAutorizacao
    PagProc->>Pagamento: confirmarAutorizacao(codigoAutorizacao)
    PagProc-->>Ctrl: pagamentoAutorizado

    %% 6. Ativacao e persistencia
    Ctrl->>Assinatura: ativar(numeroProtocolo)
    Assinatura->>Pedido: aprovar()
    Ctrl->>AssCol: adicionar(assinatura)
    Ctrl-->>Tela: exibirConfirmacao(numeroProtocolo, previsaoPrimeiraEntrega)
    Tela-->>Ator: exibirProtocoloEConfirmacao()
```

### 5.2 Diagrama de Classes de Projeto (visão estática)

Cada classe aqui existe como um arquivo `.java` no código; cada método corresponde a
uma mensagem do diagrama de sequência.

```mermaid
classDiagram
    direction TB

    class TelaAssinatura {
        <<boundary>>
        +informarCelular(numeroCelular)
        +confirmarCodigo(codigoConfirmacao)
        +selecionarPlano(idPlano)
        +informarPreferencias(tipos, endereco)
        +informarDadosCartao(dadosCartao)
    }
    class AssinaturaController {
        <<control>>
        +identificarAssinante(numeroCelular) Assinante
        +validarCodigo(codigoConfirmacao) boolean
        +escolherPlano(idPlano) PlanoAssinatura
        +criarAssinatura(assinante, plano, tipos, endereco) Assinatura
        +efetuarPagamento(assinatura, dadosCartao) String
    }
    class PedidoProcessador {
        <<control>>
        +gerarPedido(assinatura) Pedido
    }
    class PagamentoProcessador {
        <<control>>
        +processarPagamento(assinatura, dadosCartao) boolean
    }
    class PlanoCollection {
        <<collection>>
        +buscarPorId(idPlano) PlanoAssinatura
        +listarDisponiveis() List
    }
    class CardapioCollection {
        <<collection>>
        +obterCardapioSemana(plano, tipos) List
    }
    class AssinaturaCollection {
        <<collection>>
        +adicionar(assinatura) void
        +buscarPorProtocolo(numeroProtocolo) Assinatura
    }
    class Assinante {
        <<entity>>
        -numeroCelular String
        -codigoConfirmacao String
        +enviarCodigoConfirmacao() void
        +validar(codigoConfirmacao) boolean
    }
    class Assinatura {
        <<entity>>
        -numeroProtocolo String
        -status StatusAssinatura
        +ativar(numeroProtocolo) void
        +adicionarPreferencia(pref) void
    }
    class PlanoAssinatura {
        <<entity>>
        -nome String
        -quantidadeRefeicoes int
        -valor BigDecimal
    }
    class PreferenciaAlimentar {
        <<entity>>
        -tipo String
    }
    class Pedido {
        <<entity>>
        -status StatusPedido
        -valorTotal BigDecimal
        +adicionarItem(item) void
        +calcularValorTotal() BigDecimal
        +aprovar() void
    }
    class ItemPedido {
        <<entity>>
        -quantidade int
    }
    class ItemCardapio {
        <<entity>>
        -nome String
        -categoria CategoriaItem
        -disponivel boolean
    }
    class EnderecoEntrega {
        <<entity>>
        -logradouro String
        -cidade String
        -cep String
    }
    class Pagamento {
        <<entity>>
        -statusAutorizacao StatusPagamento
        +confirmarAutorizacao(codigo) void
    }
    class CartaoCredito {
        <<entity>>
        -numeroCartao String
        -nomeTitular String
    }
    class GatewayOperadoraCartao {
        <<boundary>>
        +autorizar(cartao, valor) String
    }

    TelaAssinatura ..> AssinaturaController : usa
    AssinaturaController ..> PedidoProcessador : delega
    AssinaturaController ..> PagamentoProcessador : delega
    AssinaturaController ..> PlanoCollection : consulta
    AssinaturaController ..> AssinaturaCollection : persiste
    PedidoProcessador ..> CardapioCollection : consulta
    PagamentoProcessador ..> GatewayOperadoraCartao : autoriza via

    Assinante "1" --> "0..*" Assinatura : possui
    Assinatura "1" o-- "1" PlanoAssinatura : contrata
    Assinatura "1" *-- "1..*" PreferenciaAlimentar : registra
    Assinatura "1" *-- "1" Pedido : gera
    Assinatura "1" *-- "1" EnderecoEntrega : entrega em
    Assinatura "1" --> "0..1" Pagamento : confirma via
    Pedido "1" *-- "1..*" ItemPedido : compoe
    ItemPedido "1" --> "1" ItemCardapio : referencia
    Pagamento "1" --> "1" CartaoCredito : utiliza
    PlanoCollection "1" o-- "0..*" PlanoAssinatura : gerencia
    CardapioCollection "1" o-- "0..*" ItemCardapio : gerencia
    AssinaturaCollection "1" o-- "0..*" Assinatura : gerencia
```

## 6. Correspondência Diagrama de Sequência → Código

Esta é a tabela central da entrega: cada **mensagem** do diagrama de sequência
corresponde a um **método** no código, na classe correta.

| # | Estímulo (Boundary) | Mensagem → Controle | Método de domínio / Coleção |
|---|---------------------|---------------------|-----------------------------|
| 1 | `informarCelular(numeroCelular)` | `AssinaturaController.identificarAssinante()` | `new Assinante()` + `Assinante.enviarCodigoConfirmacao()` |
| 2 | `confirmarCodigo(codigo)` | `AssinaturaController.validarCodigo()` | `Assinante.validar(codigo)` |
| 3 | `selecionarPlano(idPlano)` | `AssinaturaController.escolherPlano()` | `PlanoCollection.buscarPorId()` |
| 4 | `informarPreferencias(tipos, endereco)` | `AssinaturaController.criarAssinatura()` | `new Assinatura()`, `adicionarPreferencia()`, `PedidoProcessador.gerarPedido()` → `CardapioCollection.obterCardapioSemana()` + `Pedido.adicionarItem()` / `calcularValorTotal()` |
| 5 | `informarDadosCartao(dadosCartao)` | `AssinaturaController.efetuarPagamento()` | `PagamentoProcessador.processarPagamento()` → `GatewayOperadoraCartao.autorizar()`; `Pagamento.confirmarAutorizacao()`; `Assinatura.ativar()`; `AssinaturaCollection.adicionar()` |

---

## 7. Fluxos exercitados (principal e alternativos)

### ✅ Fluxo principal (sucesso)
1. Informe um celular → o sistema exibe o **código SMS** no terminal (simulação de envio).
2. Digite exatamente o código exibido.
3. Escolha um plano pelo ID (ex.: `P1`).
4. Informe preferências e endereço de entrega.
5. Informe um cartão válido (ex.: `4111222233334444`).
   → Assinatura **ATIVADA**, protocolo gerado e **gravado em `dados/assinaturas.csv`**.

### ⚠️ Fluxo alternativo A — código de confirmação inválido
- No passo 2, digite um código errado → o sistema recusa o acesso e encerra o fluxo.

### ⚠️ Fluxo alternativo B — pagamento negado pela operadora
- No passo 5, use um cartão terminado em `0000` (ex.: `4111222233330000`).
  → A `GatewayOperadoraCartao` **nega** a transação e a assinatura **não** é ativada
  (permanece em `AGUARDANDO_PAGAMENTO`).

---

## 8. Persistência em CSV

- **Entrada:** `dados/planos.csv` e `dados/cardapio.csv` são lidos na inicialização
  pelas Collections (substituindo o antigo objeto genérico "Banco de Dados").
- **Saída:** cada assinatura ativada é **acrescentada** em `dados/assinaturas.csv`.
- O número completo do cartão **não** é gravado (boa prática de segurança); o sistema
  mantém apenas os dados da assinatura e exibe o cartão mascarado.

Formato de `assinaturas.csv`:
```
protocolo;celular;planoId;planoNome;valorTotal;status;preferencias;endereco;previsaoEntrega
```

Exemplo de linha gravada após o fluxo principal:
```
MR1794789397024;11999998888;P1;Plano Fit Semanal;89.90;ATIVA;sem lactose|sem gluten;Rua das Flores, 123 - Centro, Sao Paulo/SP - CEP 01010-000;2026-11-18
```

---

## 9. Padrões de projeto (GRASP) aplicados

| Elemento | Padrão | Papel no código |
|----------|--------|-----------------|
| `AssinaturaController`, `PedidoProcessador`, `PagamentoProcessador` | **Controlador / Invenção Pura** | Orquestram o fluxo e isolam a fronteira do domínio |
| `PedidoProcessador.gerarPedido()` | **Criador** | Reúne os dados (assinatura + cardápio) e cria `Pedido` e `ItemPedido` |
| `Pedido.adicionarItem()` / `calcularValorTotal()` | **Especialista da Informação** | O pedido detém os itens, logo compõe e calcula o próprio total |
| `Assinante.validar()` | **Especialista da Informação** | O assinante detém o código, logo valida a si mesmo |
| `PlanoCollection`, `CardapioCollection`, `AssinaturaCollection` | **Baixo Acoplamento** | Isolam o acesso aos dados |
| `GatewayOperadoraCartao` | **Indireção / Baixo Acoplamento** | Isola o sistema do ator secundário (Operadora) |
