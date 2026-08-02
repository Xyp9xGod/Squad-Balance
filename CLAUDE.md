# SQUAD·BALANCE

## O que é
Ferramenta de ranking e balanceamento de times para partidas de CS2 entre amigos.
Hospedada como site estático no GitHub Pages — zero backend, dados em localStorage do navegador.

## Arquitetura
```
index.html          → app completa (HTML + CSS + JS inline, single-file)
data/matches.ndjson → seed histórico (append-only, 1 partida por linha)
```

### Armazenamento
- **localStorage** no navegador do usuário (chave `squad-roster-v1`)
- Sem banco de dados. Sem servidor. Sem API.
- O NDJSON é só o seed inicial; depois que o usuário abre o app, tudo vive no localStorage.

### Rating / Balanceamento
- `rating = (rankInicial * decay) + (performance * (1 - decay))`
- `decay = 1 / (1 + partidas / 5)` → rank inicial perde peso conforme partidas aumentam
- `performance = (mediaDano / 20) + (kd * 15) + (mediaTc * 0.3)`
- Divisão de times: brute-force todas as combinações de N/2, escolhe a com menor diferença de rating total
- rankInicial: escala 1–10, editável pelo usuário, seed para jogadores sem histórico

### Convenções
- `%TC` = Taxa de Troca/Conflito (% de rounds com participação relevante)
- KDA = Kills/Deaths/Assists
- Dano = dano total na partida

## Stack
- HTML/CSS/JS puro, zero dependências, zero build step
- Fontes: Rajdhani (display), Inter (body), JetBrains Mono (dados)
- Deploy: GitHub Pages direto do branch main

## Roadmap (futuro)
- [ ] Importar partida via JSON (upload de arquivo)
- [ ] Importar partida via imagem (print do scoreboard) usando API Anthropic
- [ ] Exportar/importar roster completo (backup/restore)
- [ ] Histórico de partidas visualizável no app
- [ ] Gráfico de evolução de rating por jogador
- [ ] Modo compartilhado (Cloudflare KV ou GitHub Gist como backend)
