# Inbox Cursos Clipper

Extensão Manifest V3 (Vivaldi, Chrome, Edge, Brave) que salva o HTML da aba atual com **1 atalho**, sem abrir janela nem diálogo.

Feita para juntar páginas de cursos numa pasta só (`inbox-cursos`) e processar depois.

## Como funciona

1. Você aperta **Alt+Shift+S** (ou clica no ícone).
2. A extensão lê o HTML da aba, incluindo iframes.
3. Salva um arquivo `.html` na pasta de downloads do navegador.
4. Mostra o aviso "Salvo: ..." na própria página.

Páginas internas (`chrome://`, `vivaldi://`) são ignoradas.

## Instalação

1. Baixe ou clone este repositório.
2. Abra `vivaldi://extensions` (Chrome: `chrome://extensions`, Edge: `edge://extensions`).
3. Ligue o **Modo do desenvolvedor**.
4. Clique em **Carregar sem compactação** e escolha a pasta do repositório.
5. Fixe o ícone na barra, se quiser.

## Onde o arquivo é salvo

```
<pasta de downloads do navegador>/inbox-cursos/AAAAMMDD-HHMMSS_titulo-da-pagina.html
```

Exemplo no Windows:

```
C:\Users\SEU_USUARIO\Downloads\inbox-cursos\20261205-151919_aws-skill-builder.html
```

- O título vira um "slug": minúsculas, sem acento, hífens, máximo 60 caracteres.
- Se o nome já existir, o navegador acrescenta `(1)`, `(2)`...
- A primeira linha do arquivo é um comentário com `SOURCE_URL`, `SAVED_AT` e o número de frames.

## Guia de configuração

### Mudar a subpasta de destino

Em `background.js`, procure:

```js
const filename = `inbox-cursos/${timestamp()}_${slugify(top.title)}.html`;
```

Troque `inbox-cursos` pelo nome que quiser (ex.: `meus-estudos`). Subpastas aninhadas funcionam: `estudos/aws`.

### Mudar a pasta base (fora de Downloads)

A extensão só grava dentro da pasta de downloads do navegador. Para mudar a base:

- Vivaldi: `vivaldi://settings/downloads` → **Local de download**.
- Chrome/Edge/Brave: Configurações → Downloads → **Local**.

Desative **"Perguntar onde salvar cada arquivo"**. Se ficar ligado, o navegador abre uma janela.

### Mudar o atalho

Sem editar código: abra `vivaldi://extensions/shortcuts` (Chrome: `chrome://extensions/shortcuts`) e redefina **Salvar página atual em inbox-cursos**.

Pelo código: edite `manifest.json`:

```json
"commands": {
  "save-page": {
    "suggested_key": { "default": "Alt+Shift+S" }
  }
}
```

O `suggested_key` só vale na primeira instalação. Depois, mude pela página de atalhos.

### Mudar o formato do nome

Em `background.js`:

- `timestamp()` gera `AAAAMMDD-HHMMSS`.
- `slugify()` limpa o título e limita a 60 caracteres (`.slice(0, 60)`).

### Salvar só o frame principal

Em `captureAndSave`, troque `allFrames: true` por `allFrames: false`. O arquivo fica menor, mas perde conteúdo de iframes (comum em plataformas de curso).

### Depois de editar

Vá em `vivaldi://extensions` e clique em **Recarregar** na extensão.

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| Abre janela "Salvar como" | "Perguntar onde salvar" está ligado nas configurações de download |
| Atalho não faz nada | Conflito com outro atalho. Redefina em `extensions/shortcuts` |
| Nada acontece em uma aba | É página interna (`chrome://`, `vivaldi://`) ou a Web Store |
| HTML sem o conteúdo do curso | Conteúdo carrega depois ou fica em iframe. Espere carregar e mantenha `allFrames: true` |

## Permissões

- `activeTab` e `scripting`: ler o HTML da aba atual.
- `downloads`: gravar o arquivo.
- `<all_urls>`: permitir leitura em qualquer site.

Nada é enviado para fora. Tudo roda local.
