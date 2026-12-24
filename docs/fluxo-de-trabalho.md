# Fluxo de trabalho

## Mudanças

- A `main` está sempre pronta para publicar. Nada entra nela sem pull request e CI verde.
- Branch curta, com o tipo na frente: `feat/assunto`, `fix/assunto`, `docs/assunto`, `chore/assunto`.
- Commits em português, no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/), um assunto por commit.
- O autor do commit é o Luan (`Luan Nesi <10261330+luannesi@users.noreply.github.com>`), e o Claude entra como coautor, na última linha da mensagem: `Co-Authored-By: Claude <noreply@anthropic.com>`.

## Versões

- `versionName` segue o [versionamento semântico](https://semver.org/lang/pt-BR/) e o `CHANGELOG.md` diz o que mudou para quem usa.
- Cada versão publicada tem uma tag `vX.Y.Z` e um release.

## Arquivos de todo repositório

| Arquivo | Conteúdo |
|---|---|
| `README.md` | O que é, como instalar, como desenvolver e a autoria |
| `CHANGELOG.md` | Mudanças por versão |
| `CONTRIBUTING.md` | Regras de quem contribui |
| `CLAUDE.md` | O que um agente precisa ler antes de mudar algo |
| `situacao-projeto.md` | Versão atual e pendências |
| `docs/adr/` | Decisões, uma por arquivo |

## Decisões (ADR)

Uma decisão importante vira um arquivo com contexto, decisão e consequências. ADR aceito não é reescrito: uma decisão nova substitui a antiga e as duas se apontam.

## CI

Confere nomes de arquivos, estilo do código, testes e análise estática. Em apps, também abre as telas em cada modo e publica uma versão de teste para instalar.

## Segredos

- Chaves, senhas e tokens nunca entram no Git. Ficam nos *secrets* do GitHub, com uma cópia guardada fora dele.
- Nenhum pedido de senha ou token em conversa com agente.
- A única exceção é a chave que assina versões de teste, que não protege nada.

## Permissões

Pedir o mínimo, na hora em que for preciso, e funcionar sem as opcionais. No Android, não usar o serviço de Acessibilidade sem necessidade real: aplicativos de banco podem se recusar a funcionar.
