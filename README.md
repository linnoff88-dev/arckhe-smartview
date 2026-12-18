# SmartView — inteligência visível

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![SmartView — inteligência visível](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-smartview/guia/)

## O que é

SmartView é um modelo em texto, pronto para copiar, que mede se um produto digital se explica sozinho. Serve para quem cria sistemas, apps ou sites, com ou sem agentes de IA. Você usa de dois jeitos: como **diagnóstico** de um sistema que já existe, ou como **seção do PRD** (o documento de requisitos) de um sistema que ainda vai nascer. No fim sai uma nota com número, letra e cor, e uma lista curta do que corrigir e do que remover. Não precisa instalar nada: é só ler e preencher, ou pedir para o Claude Code ou o Codex rodar a skill.

## 📖 Guia de uso

Guia completo (landing + passo a passo + calculadora de nota): **https://linnoff88-dev.github.io/arckhe-smartview/guia/**

## O que tem aqui

| Arquivo | Para quê |
|---------|----------|
| [`modelo/rubrica.md`](modelo/rubrica.md) | As 6 perguntas por elemento, os 10 testes de sistema e a nota (número + letra + cor) |
| [`modelo/diagnostico.md`](modelo/diagnostico.md) | Modelo para auditar um sistema pronto |
| [`modelo/prd-secao.md`](modelo/prd-secao.md) | Bloco para colar no PRD/plano: 10 portões de oportunidade + requisitos de experiência + critério de pronto |
| [`exemplos/diagnostico-exemplo.md`](exemplos/diagnostico-exemplo.md) | Diagnóstico preenchido (sistema fictício) |
| [`https://linnoff88-dev.github.io/arckhe-smartview/guia/](https://linnoff88-dev.github.io/arckhe-smartview/guia/) | Skill para Claude Code / Codex rodar o diagnóstico ou escrever a seção do PRD |

## Uso rápido

```bash
git clone https://github.com/linnoff88-dev/arckhe-smartview
cp -r smartview/skill/smartview ~/.claude/skills/   # Claude Code
cp -r smartview/skill/smartview ~/.agents/skills/   # Codex
```

Depois, no agente:

- `diagnóstico smartview de https://meusistema.com`
- `adiciona a seção smartview no docs/PRD.md`

## A ideia em uma frase

> Se um estranho não diz o que o seu produto faz em 5 segundos, nenhuma quantidade de recurso salva.

---

Projeto aberto do [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-smartview/guia/). Licença MIT.
