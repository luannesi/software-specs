# Família de apps

| App | Faz | Repositório | Identificador |
|---|---|---|---|
| **Klip** | Guarda links, textos e imagens de outros apps | `coletas-app` | `br.luan.coletas` |
| **Nyte** | Escurece a tela além do mínimo | `night-app` | `app.crepusculo` |
| **Lyst** | Listas de compras | `app-listas` | `com.applistas` |
| **Tawk** | Transcreve e organiza reuniões | `snow-flakes-app` | `com.snowflakes.notes` |
| **Skan** | Digitaliza documentos e fotos | `scancam-app` | `br.luan.scancam` |

## Nomes

- Quatro letras, com a grafia alterada de uma palavra inglesa curta que lembre a função: clip, night, list, talk, scan.
- Inicial diferente das já usadas.
- App novo: propor de três a cinco nomes, avisar de conflitos conhecidos com marcas e deixar o Luan escolher. Lyst e Tawk já são nomes de empresas: conferir antes de publicar em loja.
- O nome visível pode mudar. O identificador interno, nunca: mudá-lo obriga a desinstalar e apaga os dados.

## Tecnologia

- Kotlin, Jetpack Compose e Material 3. Regras que não dependem do Android ficam em um módulo Kotlin puro, com testes.
- O módulo `familia` traz tema, componentes, ícones, modos e a tela de Ajustes. É copiado igual para todos os repositórios com `ferramentas/base-familia.sh`, e a CI falha se ele divergir.
- Cores, textos, espaços e ícones só pelo módulo `familia`.
- O que serve para dois apps vai para `familia`.

## Dados

- Ficam no aparelho. Nada sai dele sem a pessoa pedir.
- Funciona sem internet e sem conta.
- Texto em imagem é lido no próprio celular, com o modelo dentro do app. Biblioteca que manda estatísticas de uso tem esse envio desligado.
- A busca acha o conteúdo, não só o título, sem diferenciar acento, e mostra o trecho.
- Atualizar nunca perde dados: formato novo continua lendo o antigo, e há teste para isso.

## Versão de teste

Instala ao lado da normal, com o nome "… teste", e fica no release **teste** de cada repositório. Uma versão de teste atualiza a outra.

## Pontos iguais em todos

- **Tela inicial** com o mesmo desenho, sem exceção: `MainScreen` e `ZenHome`, da base comum. Sem abas, menu lateral ou botão flutuante. Veja [modos de uso](modos-de-uso.md).
- **Ajustes** é uma tela, aberta pela engrenagem no canto superior direito. Modo primeiro, aparência em seguida.
- Lista agrupada por dia. Tocar abre, segurar mostra opções, arrastar exclui com Desfazer.
