# Nomes de arquivos em projetos de software

Aplica o [guia de nomenclatura](guia-nomenclatura-arquivos.md) a repositórios de código. O guia vale sempre; este documento resolve os casos que ele não cobre.

## Qual formato usar

| Arquivo | Formato | Exemplo |
|---|---|---|
| Documentação, scripts, configuração própria | Evergreen | `assinatura-apk.md`, `gerar-icones.py` |
| Versão publicada, relatório, ata, medição | Temporal | `2026-12-23_SKAN_aplicativo-android_v05.apk` |
| Arquivo que o app entrega à pessoa | Temporal | `2026-12-23_contrato-de-locacao_v01.pdf` |
| Série gerada de uma vez | Temporal, com projeto e sequencial | `2026-12-23_SKAN_001_contrato-de-locacao_v01.jpg` |
| Registro que nunca é revisado | Temporal, sem versão | `2026-12-23_KLIP_youtube-091011-ab12cd34.md` |

No APK publicado, `vNN` é o `versionCode`; o número semântico (`0.4.0`) fica na tag e no título do release.

## Exceções

Só escapam os nomes que uma linguagem ou ferramenta exige:

- **GitHub, Git e agentes:** `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE`, `CLAUDE.md`, `AGENTS.md`, `pull_request_template.md` e arquivos que começam com ponto.
- **Gradle e Android:** `build.gradle.kts`, `AndroidManifest.xml`, `libs.versions.toml` e semelhantes. Em `res/`, só `a-z`, `0-9` e `_`.
- **Kotlin e Java:** o arquivo leva o nome da classe, como `MainActivity.kt`.
- **ADR:** número de quatro dígitos na frente, para citar a decisão: `0004-tres-modos-de-uso.md`. A descrição segue o guia.
- **Versão de teste:** nome fixo, porque o endereço de download não pode mudar: `skan-teste.apk`.

## Leitura do guia

- A regra "somente minúsculas" vale para a descrição. A sigla do projeto e os selos `_APROVADO` e `_OFICIAL` ficam em maiúsculas, como nos exemplos do guia.
- Siglas dos apps: `KLIP`, `NYTE`, `LYST`, `TAWK`, `SKAN`.

## Nome de repositório

Em inglês, em kebab-case, de duas a três palavras: `software-specs`. Os repositórios que já existem mantêm o nome.

## O que já existe

Arquivos internos de um app, que ninguém vê, não precisam seguir o guia. Nomes já gravados em aparelhos e em repositórios de dados não são trocados, para não quebrar vínculos: o padrão vale do momento da adoção em diante.

## Conferência

`ferramentas/conferir-nomes.py` lista o que foge do padrão e falha na CI. Para acrescentar uma exceção, mude o script e este documento juntos.
