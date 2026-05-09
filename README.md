# Currículo visual A4 com ações

Versão HTML/CSS fiel ao redesign visual enviado, com:

- layout responsivo para web;
- impressão em uma única página A4 via `print.css`;
- botão de imprimir/salvar como PDF;
- botão de compartilhar com opções PDF e imagem;
- botão de baixar currículo em PDF;
- exports prontos em `exports/`.

## Como usar

Abra `index.html` no navegador.

## Ações

- **Imprimir**: abre o diálogo nativo do navegador. Escolha "Salvar como PDF" para gerar um PDF pela impressora do sistema.
- **Compartilhar**: tenta usar a Web Share API para compartilhar `exports/curriculo-rafael-scarpato.pdf` ou `exports/curriculo-rafael-scarpato.png`. Se o navegador não suportar, baixa o arquivo.
- **Baixar currículo**: baixa diretamente o PDF pronto.

## Arquivos principais

```txt
index.html
styles.css
print.css
assets/rafael-scarpato.png
exports/curriculo-rafael-scarpato.pdf
exports/curriculo-rafael-scarpato.png
```

## Observação

A opção de compartilhamento de arquivos funciona melhor quando o site está publicado em HTTPS. Em ambiente local, o fallback de download é usado quando necessário.
