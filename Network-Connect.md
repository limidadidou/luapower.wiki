# 🌐 Wiki: `network_connect.lua` (`lib/network_connect.lua`)

O **`network_connect.lua`** (referenciado no código como `lib/network_connect.lua`) é um módulo utilitário em Lua para baixar conteúdo remoto via CLI (`curl`, com *fallback* para PowerShell), compilar/executar trechos Lua remotos e registrar módulos dinamicamente em `package.loaded`.

## 📑 Índice

* [Requisitos e Funcionamento](#-requisitos-e-funcionamento)
* [Instalação e Importação](#-instalação-e-importação)
* [Referência da API](#-referência-da-api)
  * [`M.buscar(url, opts)`](#mbuscarurl-opts)
  * [`M.executar(url, opts)`](#mexecutarurl-opts)
  * [`M.importar(nome_modulo, url, opts)`](#mimportarnome_modulo-url-opts)
* [Segurança e Riscos](#-segurança-e-riscos)
* [Exemplos de Uso](#-exemplos-de-uso)

## ⚙️ Requisitos e Funcionamento

* **Subprocessos:** Utiliza `io.popen` para executar comandos externos.
* **Download primário:** `curl -fsSL "<url>"`.
* **Fallback (Windows/PowerShell):** Se `curl` falhar ou retornar vazio (e `opts.fallback_powershell ~= false`), tenta `powershell -NoProfile -Command "(Invoke-WebRequest -Uri '<url>' -UseBasicParsing).Content"`.

## 🚀 Instalação e Importação

Coloque o arquivo em `lib/network_connect.lua` e importe-o usando `require`:

```lua
local net = require("lib.network_connect")
```

## 📖 Referência da API

### `M.buscar(url, opts)`

Baixa o conteúdo bruto de uma URL (tipicamente HTTPS) usando `curl` e, opcionalmente, PowerShell como alternativa.

* **Parâmetros:**
  * `url` *(string)*: URL não vazia (validada via `assert`).
  * `opts` *(table, opcional)*:
    * `fallback_powershell` *(boolean)*: Se `false`, desativa o fallback para PowerShell. Padrão: `true`.
* **Retorno:**
  * Sucesso: `conteudo` *(string)*
  * Falha: `nil, erro` *(string)*

### `M.executar(url, opts)`

Baixa o conteúdo da `url`, compila com `load()` e executa o *chunk* protegido por `pcall()` (análoga a `iex(irm())`).

* **Parâmetros:**
  * `url` *(string)*: URL do script Lua remoto.
  * `opts` *(table, opcional)*:
    * Inclui as opções de `M.buscar` (`fallback_powershell`).
    * `permitir_bytecode` *(boolean)*: Se `true`, usa modo `"bt"` em `load()`; caso contrário, usa `"t"` (apenas texto).
    * `ambiente` *(table)*: Ambiente (`_ENV`) passado para `load()`.
* **Retorno:**
  * Sucesso: `resultado` (retorno do script executado)
  * Falha: `nil, mensagem_de_erro` *(string)*

### `M.importar(nome_modulo, url, opts)`

Baixa e executa um módulo Lua remoto, armazenando o resultado em `package.loaded[nome_modulo]` para reutilização via `require()`.

* **Parâmetros:**
  * `nome_modulo` *(string)*: Chave não vazia para `package.loaded` (validada via `assert`).
  * `url` *(string)*: URL do módulo Lua.
  * `opts` *(table, opcional)*:
    * `recarregar` *(boolean)*: Se `true`, ignora o cache em `package.loaded` e baixa novamente.
    * Demais opções repassadas para `M.executar` / `M.buscar`.
* **Retorno:**
  * Cache hit: retorna `package.loaded[nome_modulo]`.
  * Sucesso: retorna o módulo retornado pelo script (ou `true` se o retorno for `nil`).
  * Falha: `nil, mensagem_de_erro` *(string)*.

## 🔒 Segurança e Riscos

* **Execução remota de código (RCE):** `M.executar` e `M.importar` executam código vindo da rede. Use apenas com fontes confiáveis e HTTPS.
* **Injeção em comandos:** A montagem de strings para `io.popen` faz apenas substituições básicas de aspas; URLs malformadas ou com caracteres especiais podem quebrar o comando.
* **Bytecode:** Manter `permitir_bytecode` desativado (`false` / modo `"t"`) reduz o risco de carregar binários manipulados.

## 💡 Exemplos de Uso

```lua
local net = require("lib.network_connect")

-- 1. Apenas baixar conteúdo
local texto, err = net.buscar("https://example.com/config.txt", { fallback_powershell = false })
if not texto then
    print("Falha ao buscar:", err)
end

-- 2. Importar módulo remoto com ambiente restrito
local mod, err_mod = net.importar("meu_modulo_remoto", "https://example.com/modulo.lua", {
    ambiente = { print = print, tonumber = tonumber }
})
if not mod then
    print("Falha ao importar:", err_mod)
end
```