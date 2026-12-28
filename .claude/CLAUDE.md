# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Site público ar-elia.com, em português e inglês. HTML estático no GitHub Pages: o que entra em `main` fica publicado. Não há build, dependências nem testes.

Este ficheiro está em `.claude/` e não na raiz para o GitHub Pages não o publicar (o Jekyll ignora pastas começadas por `.` ou `_`). O repositório é público: não escrever aqui nada interno da empresa.

## Comandos

```bash
python3 -m http.server 8000               # ver o site localmente
node _traducao/extrair.js pagina.html     # lista o texto traduzível de uma página
node _traducao/construir.js [dicionário]  # gera en/ a partir do português
node _traducao/sitemap.js                 # reescreve o sitemap.xml
```

## Estado do gerador inglês: ler antes de o correr

O `_traducao/LEIA-ME.md` diz que `en/` não se edita à mão. Deixou de ser verdade: em novembro de 2026 as páginas PT e EN foram alteradas diretamente e os dicionários (`_traducao/dic-*.js`) não acompanharam.

- `construir.js` substitui hoje texto inglês correto por português em todas as páginas que gera. Uma corrida completa acusa 261 restos: parte são falsos alarmes (emails, morada), mas há frases inteiras.
- `sitemap.js` retira do sitemap `arelia-pico.html`, `en/peak-calculator.html`, `canal-denuncias.html` e `politica-denuncias.html`, que não estão na sua lista.

Enquanto os dicionários não forem atualizados, alterar a página PT e a EN à mão, no mesmo commit, e editar o `sitemap.xml` diretamente. Se for mesmo preciso correr um gerador, ver o `git diff` antes de fazer commit.

## Estrutura

- Cada página é um ficheiro completo, com o CSS e o JavaScript lá dentro. Não há folha de estilos nem modelo comum: uma mudança no cabeçalho, rodapé, menu ou aviso de cookies repete-se em todas as páginas PT e EN.
- Os pares PT/EN estão no array `PAGINAS` de `_traducao/construir.js`, mais `arelia-pico.html` com `en/peak-calculator.html`. As versões ligam-se por `hreflang` recíproco e pelo seletor de idioma.
- `canal-denuncias.html` e `politica-denuncias.html` são geradas pela pasta `site-canal-denuncias/` do repositório da app de gestão: alterar lá. Só existem em português e não têm análise de tráfego, cookies nem WhatsApp, de propósito. O formulário envia para a API da app de gestão.
- O rodapé (classes `rf-*`) é injetado por `site-rodape.cjs`, dessa mesma pasta.
- O `404.html` é bilingue e serve também `/en/`. Os links dele têm de ser absolutos.
- O formulário de contacto usa o Web3Forms.
- O `.gitattributes` fixa os fins de linha em LF.

## Ao mudar uma página

- O texto repete-se fora do corpo: `<title>`, `meta`, Open Graph e JSON-LD (incluindo as perguntas frequentes). Mudar em todos.
- Página nova: `hreflang` nas duas versões, `sitemap.xml`, `llms.txt` e links internos.
- O `llms.txt` descreve a empresa e as páginas para modelos de IA. Atualizar quando mudar um facto.

## O que o site não pode afirmar

- Cobertura em Lagos ou Faro. Essas páginas falam do mercado e dizem que a viabilidade se avalia caso a caso.
- Renting de lençóis ou rastreio digital de peças como serviços disponíveis: são "em breve".
- Certificações, números de clientes ou história anterior a 2026.
- Números de referência do setor, ou resultados das calculadoras, como medições, preços ou propostas da Arelia.
- O prazo é de 24 horas em dias úteis.
