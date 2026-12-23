# 📚 Wiki: `luasay.lua` (`lib/iox.lua`)

O **`luasay.lua`** (referenciado no código como `lib/iox.lua`) é uma biblioteca utilitária em Lua para melhorar a interação no terminal (CLI). Ela oferece suporte a cores ANSI, efeito de máquina de escrever, validação de entrada de dados (texto e números), confirmações interativas e menus de seleção.

---

## 📑 Índice

- [Instalação e Importação](#-instalação-e-importação)
- [Tabela de Cores (`M.cores`)](#-tabela-de-cores-mcores)
- [Referência da API](#-referência-da-api)
  - [`M.escrever(texto, opts)`](#mescrevertexto-opts)
  - [`M.digitar(texto, delay, cor)`](#mdigitartexto-delay-cor)
  - [`M.ler_texto(prompt, opts)`](#mler_textoprompt-opts)
  - [`M.ler_numero(prompt, opts)`](#mler_numeroprompt-opts)
  - [`M.confirmar(prompt, padrao)`](#mconfirmarprompt-padrao)
  - [`M.escolher(titulo, opcoes)`](#mescolhertitulo-opcoes)
- [Exemplo Completo de Uso](#-exemplo-completo-de-uso)

---

## 🚀 Instalação e Importação

Coloque o arquivo no seu projeto (por exemplo, em `lib/iox.lua` ou `luasay.lua`) e importe-o usando `require`:

```lua
local iox = require("lib.iox") -- ou require("luasay")
```

> **Nota sobre dependências:** A função `M.digitar` tenta usar a biblioteca `socket` (`LuaSocket`) para pausas mais eficientes. Se não estiver instalada, ela faz um *fallback* automático usando `os.clock()` (espera ocupada leve), funcionando sem dependências externas.

---

## 🎨 Tabela de Cores (`M.cores`)

A biblioteca expõe a tabela `M.cores` contendo códigos de escape ANSI para estilização de texto no terminal:

| Chave | Código ANSI | Descrição |
| :--- | :--- | :--- |
| `reset` | `\27[0m` | Reseta a formatação/cor do terminal |
| `negrito` | `\27[1m` | Texto em negrito |
| `vermelho` | `\27[31m` | Cor vermelha |
| `verde` | `\27[32m` | Cor verde |
| `amarelo` | `\27[33m` | Cor amarela |
| `azul` | `\27[34m` | Cor azul |
| `ciano` | `\27[36m` | Cor ciano |

---

## 📖 Referência da API

### `M.escrever(texto, opts)`
Escreve um texto no terminal com suporte opcional a cor, negrito e controle de quebra de linha. Realiza `io.flush()` automaticamente.

* **Parâmetros:**
  * `texto` *(any)*: Conteúdo a ser exibido (convertido via `tostring`).
  * `opts` *(table, opcional)*:
    * `cor` *(string)*: Nome da cor presente em `M.cores` (ex: `"verde"`, `"vermelho"`).
    * `negrito` *(boolean)*: Se `true`, aplica o estilo negrito ao texto.
    * `nova_linha` *(boolean)*: Se `false`, não adiciona `\n` ao final. Padrão: `true`.

* **Exemplo:**
```lua
iox.escrever("Carregando...", { cor = "amarelo", nova_linha = false })
iox.escrever(" OK!", { cor = "verde", negrito = true })
```

---

### `M.digitar(texto, delay, cor)`
Exibe o texto caractere por caractere, simulando um efeito de máquina de escrever, e adiciona uma quebra de linha ao final.

* **Parâmetros:**
  * `texto` *(string)*: Mensagem a ser digitada.
  * `delay` *(number, opcional)*: Tempo em segundos entre cada caractere. Padrão: `0.03`.
  * `cor` *(string, opcional)*: Nome da cor presente em `M.cores`.

* **Exemplo:**
```lua
iox.digitar("Bem-vindo ao sistema!", 0.05, "ciano")
```

---

### `M.ler_texto(prompt, opts)`
Solicita uma entrada de texto do usuário com suporte a valor padrão, obrigatoriedade e remoção automática de espaços extras (*trim*).

* **Parâmetros:**
  * `prompt` *(string)*: Mensagem exibida ao usuário.
  * `opts` *(table, opcional)*:
    * `padrao` *(string)*: Valor retornado caso o usuário pressione `Enter` sem digitar nada (ou em caso de EOF).
    * `cor` *(string)*: Cor do prompt. Padrão: `"ciano"`.
    * `aparar` *(boolean)*: Se `false`, não remove espaços no início e fim da entrada. Padrão: `true`.
    * `obrigatorio` *(boolean)*: Se `true`, impede o envio de texto vazio (caso não haja `padrao`), repetindo a pergunta.

* **Retorno:** `string` (ou `opts.padrao` em caso de EOF/vazio).

* **Exemplo:**
```lua
local nome = iox.ler_texto("Digite seu nome", { obrigatorio = true })
local cidade = iox.ler_texto("Sua cidade", { padrao = "Lisboa" })
```

---

### `M.ler_numero(prompt, opts)`
Solicita um número ao usuário, validando o formato, se é inteiro e se está dentro de um intervalo mínimo/máximo.

* **Parâmetros:**
  * `prompt` *(string)*: Mensagem exibida ao usuário.
  * `opts` *(table, opcional)*:
    * `padrao` *(number)*: Valor padrão caso o usuário não digite nada.
    * `cor` *(string)*: Cor do prompt. Padrão: `"ciano"`.
    * `inteiro` *(boolean)*: Se `true`, aceita apenas números inteiros.
    * `min` *(number)*: Valor mínimo permitido (inclusivo).
    * `max` *(number)*: Valor máximo permitido (inclusivo).

* **Retorno:** `number` (número validado).

* **Exemplo:**
```lua
local idade = iox.ler_numero("Qual a sua idade?", { inteiro = true, min = 0, max = 120 })
```

---

### `M.confirmar(prompt, padrao)`
Faz uma pergunta de confirmação (Sim/Não) ao usuário. Aceita `"s"`, `"sim"`, `"y"`, `"yes"` para verdadeiro, e `"n"`, `"nao"`, `"não"`, `"no"` para falso (ignora maiúsculas/minúsculas).

* **Parâmetros:**
  * `prompt` *(string)*: Pergunta a ser feita.
  * `padrao` *(boolean, opcional)*: Define o comportamento ao pressionar `Enter`.
    * `true`: exibe `(S/n)` e retorna `true` se vazio.
    * `false`: exibe `(s/N)` e retorna `false` se vazio.
    * `nil`: exibe `(s/n)` e exige uma resposta explícita.

* **Retorno:** `boolean`.

* **Exemplo:**
```lua
if iox.confirmar("Deseja continuar?", true) then
    iox.escrever("Continuando...", { cor = "verde" })
end
```

---

### `M.escolher(titulo, opcoes)`
Exibe um menu numerado a partir de uma tabela (array) e solicita que o usuário escolha um índice válido.

* **Parâmetros:**
  * `titulo` *(string)*: Cabeçalho do menu (exibido em negrito).
  * `opcoes` *(table)*: Lista (array) não vazia com as opções. Dispara um `assert` caso a tabela seja inválida ou esteja vazia.

* **Retorno:** `integer, any` — Retorna o **índice escolhido** e o **valor da opção** correspondente.

* **Exemplo:**
```lua
local idx, escolha = iox.escolher("Selecione o ambiente:", {
    "Desenvolvimento",
    "Homologação",
    "Produção"
})
iox.escrever("Você escolheu [" .. idx .. "]: " .. escolha, { cor = "verde" })
```

---

## 💡 Exemplo Completo de Uso

```lua
local iox = require("lib.iox")

iox.digitar("=== Configurador de Projeto ===", 0.02, "azul")

local projeto = iox.ler_texto("Nome do projeto", { obrigatorio = true })
local porta = iox.ler_numero("Porta do servidor", { inteiro = true, min = 1, max = 65535, padrao = 8080 })
local _, linguagem = iox.escolher("Escolha o modo:", { "Rápido", "Seguro", "Debug" })

if iox.confirmar("Confirmar criação do projeto '" .. projeto .. "'?", true) then
    iox.escrever("Projeto configurado na porta " .. porta .. " (" .. linguagem .. ")!", { cor = "verde", negrito = true })
else
    iox.escrever("Operação cancelada.", { cor = "vermelho" })
end
```