# Cláudia Hakim — Landing Page

Landing page para **Cláudia Hakim**, advogada especialista em Direito Educacional (OAB/SP 130.783),
com foco em superdotação, dupla excepcionalidade e inclusão escolar.

Arquivo único, sem dependências e sem build. É só abrir o `index.html`.

## Rodar localmente

```bash
python -m http.server 4321
# abre http://localhost:4321
```

## Stack

HTML5 + CSS + JavaScript puro. Sem framework, sem bibliotecas. Única
dependência externa são as fontes do Google Fonts (Fraunces e Inter),
carregadas de forma assíncrona.

## Identidade

Paleta própria, criada para o nicho: petróleo profundo (autoridade serena,
neurociência), marfim quente (acolhimento, leitura longa) e âmbar (a cor da
descoberta). Sem balança, sem martelo, sem coluna — o clichê forense foi
evitado de propósito.

## O que já está verificado

- 183 blocos de texto varridos, zero falhas de contraste WCAG AA
- 48 elementos focáveis, todos com nome acessível
- Um único H1, sem salto de hierarquia de headings
- JSON-LD válido (Attorney, Person, FAQPage, WebSite)
- Zero erro de console e zero overflow horizontal em 375 / 768 / 1280px
- Formulário: validação, máscara de telefone (10 e 11 dígitos), foco no
  primeiro erro e feedback acessível via `aria-live`

## Pendências antes de publicar

- [ ] **Fotos da Cláudia** — dois espaços marcados no HTML com o comentário
      `SUBSTITUIR` e as dimensões. Não usar banco de imagens.
- [ ] **Número de WhatsApp** — hoje é o placeholder `5511000000000`, em 3 lugares.
- [ ] **Backend do formulário** — o envio é simulado; o ponto de integração
      está comentado no JS.
- [ ] **Domínio real** — `claudiahakim.adv.br` está chutado no canonical e nas
      tags Open Graph.

## Conteúdo

Todos os dados profissionais vieram de fontes públicas: [Instagram](https://www.instagram.com/claudia_hakim/),
[Jusbrasil](https://claudiahakim.jusbrasil.com.br/), [LinkedIn](https://www.linkedin.com/in/claudia-hakim-8a219412a/)
e [YouTube](https://www.youtube.com/channel/UCAHsLO51Trs5TxERpwtailA).
Nenhum prêmio, certificação ou resultado foi inventado. Não há depoimentos
porque não foi encontrado nenhum verificável.

A página traz o aviso do Provimento nº 205/2021 do CFOAB e não contém promessa
de resultado, em conformidade com o Código de Ética e Disciplina da OAB.
