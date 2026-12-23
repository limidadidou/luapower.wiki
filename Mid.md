# 🎵 Wiki: `mid.lua` (`lib/midi_player.lua`)

O **`mid.lua`** (referenciado no código como `lib/midi_player.lua`) é um módulo utilitário em Lua voltado para **Windows** que reproduz arquivos MIDI delegando a execução ao Windows Media Player legado (`wmplayer.exe`). Ele inclui verificação de existência do arquivo, normalização de separadores de caminho e controle de execução síncrona (bloqueante) ou assíncrona.

## 📑 Índice

* [Requisitos e Compatibilidade](#-requisitos-e-compatibilidade)
* [Instalação e Importação](#-instalação-e-importação)
* [Referência da API](#-referência-da-api)
  * [`M.tocar(caminho, opts)`](#mtocarcaminho-opts)
  * [`M.tocar_onestop(opts)`](#mtocar_onestopopts)
* [Tratamento de Erros e Limitações](#-tratamento-de-erros-e-limitações)
* [Exemplos de Uso](#-exemplos-de-uso)

## 🖥️ Requisitos e Compatibilidade

* **Sistema operacional:** Windows (depende de `cmd.exe` / `start` via `os.execute` e caminhos no padrão Windows).
* **Player esperado:** `C:\Program Files (x86)\Windows Media Player\wmplayer.exe`.
* **Arquivo padrão:** `C:\Windows\Media\onestop.mid` (usado quando `caminho` é omitido ou via `M.tocar_onestop`).

## 🚀 Instalação e Importação

Salve o arquivo em `lib/midi_player.lua` (ou `mid.lua`) e importe-o com `require`:

```lua
local midi = require("lib.midi_player") -- ou require("mid")
```

## 📖 Referência da API

### `M.tocar(caminho, opts)`

Verifica se o arquivo MIDI existe e abre o `wmplayer.exe` para reproduzi-lo.

* **Parâmetros:**
  * `caminho` *(string, opcional)*: Caminho para o arquivo `.mid`. Se omitido/`nil`, usa `"C:\\Windows\\Media\\onestop.mid"`.
  * `opts` *(table, opcional)*:
    * `bloquear` *(boolean)*: Se `true`, aguarda o encerramento do processo `wmplayer.exe` antes de retornar. Se `false`/omitido, dispara via `start "wmplayer" ...` sem bloquear o script.
* **Retorno:**
  * Sucesso: `true`
  * Falha: `false, mensagem_de_erro` *(string)*

### `M.tocar_onestop(opts)`

Atalho conveniente que chama `M.tocar("C:\\Windows\\Media\\onestop.mid", opts)`.

* **Parâmetros:**
  * `opts` *(table, opcional)*: Mesmas opções aceitas por `M.tocar` (ex.: `{ bloquear = true }`).
* **Retorno:** Mesmo retorno de `M.tocar`.

## ⚠️ Tratamento de Erros e Limitações

* **Arquivo inexistente:** Retorna `false, "Arquivo MIDI nao encontrado: <caminho>"` antes de chamar `os.execute`.
* **Falha de execução:** Se `os.execute` falhar, retorna `false, "Falha ao executar wmplayer (<motivo>, <codigo>)"`.
* **Caminho fixo do `wmplayer.exe`:** Em instalações em outros discos, versões 64-bit sem o caminho `Program Files (x86)` ou sistemas sem o WMP legado, a chamada pode falhar.
* **Escapamento de aspas:** O módulo converte `/` para `\` e escapa `"` como `\"` antes de montar a string passada a `os.execute`.

## 💡 Exemplos de Uso

```lua
local midi = require("lib.midi_player")

-- Tocar o MIDI padrão sem bloquear o fluxo
local ok, err = midi.tocar_onestop()
if not ok then
    print("Erro:", err)
end

-- Tocar um arquivo específico aguardando o fechamento do player
local ok2, err2 = midi.tocar("assets/tema.mid", { bloquear = true })
if not ok2 then
    print("Erro:", err2)
end
```