# Escala Extra · PM

Aplicativo (PWA) para controlar as escalas extras da Polícia Militar: DEJEM, Delegada e outros tipos, com os valores a receber e o que já foi recebido.

Publicado em: https://escala-pm.lielton-medeiros.workers.dev/

## O que faz

- Calendário mensal com feriados nacionais e de São Paulo (fins de semana e feriados em vermelho).
- **Marcação** de escala (DEJEM em azul claro, Delegada em verde claro): a escala fica prevista, sem entrar nos valores, até ser confirmada.
- **Confirmação**: no dia, toque em *Confirmar*. O valor padrão do tipo é preenchido e pode ser ajustado.
- Modo de marcação rápida: escolha *Marcar DEJEM* ou *Marcar Delegada* acima do calendário e toque nos dias.
- Resumo do mês: a receber, pendente, recebido, quantidade de marcadas e previsão.
- Tipos de escala configuráveis (nome, cor e valor padrão), tema claro/escuro.
- **Valor por período (reajuste):** cada tipo pode ter um novo valor *a partir de um mês*. Escalas já lançadas mantêm o valor delas. Desde jan/2027: DEJEM R$ 320,56 e Delegada R$ 500,07 (até dez/2026: R$ 307,36 e R$ 479,44).
- Backup: exportar e importar os dados em arquivo `.json`.
- Funciona offline e pode ser instalado na tela inicial.

Os dados ficam só no aparelho (localStorage). Nada é enviado para servidor.

## Arquivos

| Arquivo | Função |
|---|---|
| `public/index.html` | O app inteiro (React 18 + Babel no navegador, sem build) |
| `public/manifest.json` | Dados do app para instalação |
| `public/sw.js` | Service worker (cache offline) |
| `public/icons/` | Ícones |
| `wrangler.jsonc` | Configuração da Cloudflare (publica a pasta `public/`) |

## Publicar uma nova versão

A Cloudflare está ligada a este repositório: cada alteração enviada para a branch `main` é publicada sozinha em https://escala-pm.lielton-medeiros.workers.dev/ em cerca de 1 minuto.

Ao mudar o app, altere também a constante `VERSAO` no `public/sw.js` (ex.: `escala-pm-v4`), para os celulares que já instalaram baixarem a atualização.
