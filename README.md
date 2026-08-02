# SQUAD·BALANCE

Ranking e balanceamento automático de times para CS2 entre amigos.

Sem servidor, sem banco de dados — roda direto no navegador via GitHub Pages.

## Como funciona

1. **Ranking**: cada jogador tem um rating calculado a partir do histórico real de partidas (dano, K/D, %TC) combinado com um rank inicial ajustável
2. **Balanceamento**: selecione os jogadores da próxima partida e o sistema sugere a divisão mais equilibrada possível
3. **Registro**: lance o resultado da partida para atualizar o ranking automaticamente

## Usar

Acesse: `https://<seu-usuario>.github.io/squad-balance/`

Ou clone e abra `index.html` no navegador — funciona 100% offline.

## Dados

Tudo fica salvo no `localStorage` do seu navegador. Para resetar, limpe os dados do site ou use o botão de reset no app.

O arquivo `data/matches.ndjson` contém o seed histórico inicial (formato append-only, uma partida por linha em JSON).
