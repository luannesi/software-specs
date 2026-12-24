# Especificações de software

Regras obrigatórias para todo software que eu desenvolver, sozinho ou com um agente. Um projeto só foge delas com um ADR que explique o motivo.

## Valem para qualquer software

| Especificação | Trata de |
|---|---|
| [Guia de nomenclatura](docs/guia-nomenclatura-arquivos.md) | Nome de todo arquivo: temporal ou evergreen |
| [Nomes em software](docs/nomes-em-software.md) | Como o guia se aplica a código, e as exceções permitidas |
| [Fluxo de trabalho](docs/fluxo-de-trabalho.md) | Branches, commits, versões, CI, decisões e segredos |
| [Estilo visual](docs/estilo-visual.md) | Cores, texto, espaço, componentes e redação |

## Valem para a família de apps Android

| Especificação | Trata de |
|---|---|
| [Família de apps](docs/familia-de-apps.md) | Klip, Nyte, Lyst, Tawk e Skan: nomes, base comum, Kotlin e dados |
| [Modos de uso](docs/modos-de-uso.md) | Zen, Minimal e Pro, e o esqueleto de cada um |
| [Padrão de ícones](docs/padrao-de-icones.md) | Ícone do app, da interface e dos widgets |

## Como usar em um projeto

1. No `CLAUDE.md` ou `AGENTS.md` do projeto, mande ler este repositório antes de mudar qualquer coisa.
2. Copie `ferramentas/conferir-nomes.py` e rode na CI.
3. Registre em `docs/adr` toda decisão que uma pessoa nova no projeto precisaria conhecer.

## Como mudar uma regra

Abra um pull request aqui, com o motivo. Depois de aprovado, leve a mudança aos projetos. Se um projeto e este repositório divergirem, vale o que está aqui.

## Autoria

Luan Nesi, com o Claude (Anthropic) como coautor.
