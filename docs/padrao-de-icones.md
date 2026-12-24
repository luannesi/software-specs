# Padrão de ícones

Todos vêm do [Lucide](https://lucide.dev) (licença ISC). Os ícones Geist, da Vercel, não têm licença aberta para uso fora dos produtos dela.

## Ícone do app

- Fundo `#0B0B0B`, com cantos de 22% do lado.
- Um símbolo do Lucide que lembre a função, inteiro em `#D9D9D6`: sem segunda cor, preenchimento, sombra, brilho, texto ou moldura.
- Traço 1,9 na grade de 24, ampliada 1,5 vez e centralizada em 108 × 108. Pontas arredondadas.
- Versão de uma cor para ícones temáticos, com o mesmo desenho.

| App | Símbolo |
|---|---|
| Klip | `bookmark` |
| Nyte | `moon` |
| Lyst | `list` |
| Tawk | `audio-lines` |
| Skan | `scan` |

App novo: propor três símbolos que ainda não estejam em uso e deixar o Luan escolher. Os arquivos são gerados por `familia/ferramentas/gerar-icone-app.py`.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 108 108">
  <rect width="108" height="108" rx="24" fill="#0B0B0B"/>
  <g transform="translate(36 36) scale(1.5)" fill="none" stroke="#D9D9D6" stroke-width="1.9" stroke-linecap="round" stroke-linejoin="round">
    <path d="M3 7V5a2 2 0 0 1 2-2h2M17 3h2a2 2 0 0 1 2 2v2M21 17v2a2 2 0 0 1-2 2h-2M7 21H5a2 2 0 0 1-2-2v-2"/>
  </g>
</svg>
```

## Widgets

- Fundo sempre `#0B0B0B`, nos dois temas e em qualquer estado.
- O estado aparece no símbolo: em linha `#D9D9D6` quando desligado, todo preenchido de branco quando ligado.
- Símbolo próprio, que não se confunda com o de outro app da família.
- Todo app tem um widget de um toque para a ação mais rápida: Klip `audio-waveform`, Nyte `moon`, Lyst `list-plus`, Tawk `circle-dot`, Skan `scan-line`.

## Interface

- Lucide em linha, traço 1,5, 20 dp, na cor de apoio. Nunca preenchido nem colorido por categoria.
- A mesma ação usa o mesmo ícone em todos os apps.
- Ícone sozinho tem sempre descrição para leitor de tela. Se ele não acrescenta nada ao texto, sai.
