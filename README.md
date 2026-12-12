# Inbox Cursos Clipper

Extensão Manifest V3 (Vivaldi/Chrome/Edge) que salva o HTML da aba atual com **1 atalho**, sem abrir janela.

## Uso
- Atalho: **Alt+Shift+S** (ou clique no ícone da extensão).
- Captura o HTML de todos os frames (inclui iframes) e mostra um aviso "Salvo: ..." na página.
- Páginas internas (`chrome://`, `vivaldi://`) são ignoradas.

## Instalação
1. Abra `vivaldi://extensions` (ou `chrome://extensions`).
2. Ative o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e escolha esta pasta.
4. Confira o atalho em `vivaldi://extensions/shortcuts` (Alt+Shift+S).

## Onde salva
Na pasta de downloads do navegador, na subpasta:

```
<Downloads>/inbox-cursos/AAAAMMDD-HHMMSS_titulo-da-pagina.html
```

Exemplo: `C:\Users\<você>\Downloads\inbox-cursos\20261205-151919_aws-skill-builder.html`

Cada arquivo começa com um comentário: `SOURCE_URL`, `SAVED_AT` e número de frames.

## Configuração
| O quê | Onde mudar |
|---|---|
| Subpasta de destino | `filename` em `background.js` (`inbox-cursos/...`) |
| Formato do nome | funções `timestamp()` e `slugify()` em `background.js` |
| Atalho | `commands` em `manifest.json` ou `vivaldi://extensions/shortcuts` |
| Pasta base (Downloads) | Configuração do navegador: Downloads → Local. Desative "Perguntar onde salvar" |

> A extensão só grava dentro da pasta de downloads do navegador. Para outro destino, mude o local de downloads do navegador.

## Permissões
`activeTab`, `scripting`, `downloads` e `<all_urls>` (necessário para ler o HTML de qualquer aba).
