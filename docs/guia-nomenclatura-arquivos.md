# Guia de Nomenclatura de Arquivos

## 1. Os Dois Formatos

Todo arquivo se enquadra em uma de duas categorias: **Temporal** (congela um momento, evento ou entrega) ou **Evergreen** (documento vivo que evolui continuamente).

* **Temporal — Completo (projetos e séries):**
  `AAAA-MM-DD_PROJETO_NNN_descricao-do-arquivo_vNN.ext`
* **Temporal — Simplificado (documentos avulsos):**
  `AAAA-MM-DD_descricao-do-arquivo_vNN.ext`
* **Evergreen (documento vivo):**
  `descricao-do-arquivo.ext`

---

## 2. Anatomia dos Blocos

| Bloco | Formato | Temporal | Evergreen | Regra |
| :--- | :--- | :---: | :---: | :--- |
| **Data** | `AAAA-MM-DD` | Obrigatório | Não usa | Padrão ISO 8601. Representa a **data de criação** do arquivo. |
| **Projeto** | `SIGLA` | Opcional | Não usa | 2 a 6 caracteres (ex.: `PRJ`, `FIN`, `LAB`). Evita perda de contexto fora da pasta. |
| **Sequencial** | `001` a `999` | Opcional | Não usa | Zeros à esquerda (*zero-padding*). Usar apenas para lotes, séries ou múltiplos arquivos no mesmo dia. |
| **Descrição** | `kebab-case` | Obrigatório | Obrigatório | Curta (2 a 5 palavras), tudo em minúsculas, sem acentos e separada por hífen. |
| **Versão** | `v01`, `v02` | Obrigatório* | Não usa | Sempre dois dígitos. Começa em `v01`. *(Omitir em documentos imutáveis, como notas fiscais).* |

---

## 3. Regras de Versionamento e Ciclo de Vida

### Arquivos Temporais (Regra da Data Fixa)
* **A data nunca muda após a criação.** Ao revisar o arquivo em outro dia, mantenha a data original e incremente apenas `vNN`. Todas as versões ficam agrupadas em sequência na pasta.
* **Versão aprovada:** Evite termos como `final` ou `definitivo`. Se o fluxo exigir destaque para a entrega oficial, adicione `_APROVADO` ou `_OFICIAL` apenas na última versão (ex.: `v03_APROVADO`).

```text
2026-12-23_PRJ_proposta-tecnica_v01.pdf   ← Criado em 23/12
2026-12-23_PRJ_proposta-tecnica_v02.pdf   ← Revisado em 26/12 (data mantida)
2026-12-23_PRJ_proposta-tecnica_v03.pdf   ← Aprovado em 29/12 (data mantida)
```

### Arquivos Evergreen (Documentos Vivos)
* **Nome imutável:** Nunca adicione data ou versão. Isso preserva links internos (em wikis, notas bidirecionais, repositórios ou referências em código). O histórico fica sob responsabilidade do Git, nuvem ou ferramenta de notas.
* **Exportação (*Snapshot*):** Quando um documento Evergreen precisar ser enviado externamente ou congelado para auditoria, gere uma cópia no padrão Temporal:
  `manual-operacao.md` → `2026-12-23_PRJ_manual-operacao_v01.pdf`

---

## 4. Regras de Compatibilidade

1. **Separadores distintos:** Use `_` exclusivamente para separar **blocos** e `-` apenas para separar **palavras dentro da descrição**. Assim, qualquer script consegue extrair metadados com um `split("_")` limpo.
2. **Somente caracteres ASCII:** Use apenas `a-z`, `0-9`, `-` e `_`. Sem acentos ou cedilha (`relatorio-producao`, nunca `relatório-produção`).
3. **Sem espaços nem caracteres reservados:** Nunca use espaços ou `/ \ : * ? " < > |`.
4. **Minúsculas consistentes:** Evita duplicatas ou erros entre sistemas sensíveis a maiúsculas (Linux) e insensíveis (Windows/macOS).

---

## 5. Exemplo de Convivência na Mesma Pasta

Na ordenação alfabética padrão, arquivos temporais ficam automaticamente agrupados no topo por data, e os arquivos Evergreen ficam listados logo abaixo por assunto:

```text
2026-12-10_ALPHA_ata-kickoff_v01.md
2026-12-18_ALPHA_001_amostra-sensor-rgb_v01.csv
2026-12-18_ALPHA_002_amostra-sensor-rgb_v01.csv
2026-12-23_ALPHA_relatorio-metricas_v01.pdf
2026-12-23_ALPHA_relatorio-metricas_v02.pdf
2026-12-23_FIN_nota-fiscal-fornecedor.pdf
arquitetura-sistema.md
checklist-deploy.md
decisoes-tecnicas.md
guia-nomenclatura-arquivos.md
```