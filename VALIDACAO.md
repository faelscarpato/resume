# Validação da versão A4 com ações

## Resultado

- PDF exportado em **1 página A4**.
- `print.css` contém `@page size: A4`.
- `html` e `body` no modo print estão com `width: 210mm` e `height: 297mm`.
- Toolbar de ações oculta na impressão.
- Arquivos de compartilhamento/baixar gerados em `exports/`.

## Acessibilidade e interação

- `lang="pt-BR"` presente.
- `meta viewport` presente.
- Skip link presente.
- Botões com `aria-label`, `aria-haspopup`, `aria-expanded` e menu com `role="menu"`.
- Foco visível aplicado em links e botões.
- Tamanho mínimo dos botões: 44px.
- Fallback de download quando compartilhamento de arquivo não estiver disponível.

## Contraste estimado

- Branco sobre azul-marinho: 18.17:1.
- Dourado sobre azul-marinho: 10.27:1.
- Azul-marinho sobre branco: 18.17:1.

## Arquivos exportados

- `exports/curriculo-rafael-scarpato.pdf`
- `exports/curriculo-rafael-scarpato.png`

## Verificação de renderização

O PDF foi renderizado para imagem em 200 DPI e confirmado como uma única página, com área inferior livre e sem segunda página.
