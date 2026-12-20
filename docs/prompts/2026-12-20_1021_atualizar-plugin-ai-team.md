---
date: 2026-12-20
hora: 1021
domain: governanca
porte: G
status: aberto
registro_de_entrega: pendente
issues: nenhuma (manutencao do pacote, sem issue no repositorio)
---

# atualizar-plugin-ai-team

## Prompt 1 — 2026-12-20 10:21

> o plugin ai-team está desatualizado, proceda a atualização

**Intencao:** atualizar o plugin ai-team instalado para a versao publicada.

**Inferencias:** o `/plugin` dizia "latest" porque o clone do marketplace nao conseguia buscar por SSH; a atualizacao foi feita por HTTPS com o login do `gh`.

## Prompt 2 — 2026-12-20 (comando /ai-team:atualizar, sem argumentos)

> /ai-team:atualizar

**Intencao:** alinhar o projeto a versao instalada (plano, delta e aplicacao com uma confirmacao).

**Inferencias:** projeto sem `modelo.versao`; o delta foi medido de 1.16.0 (versao instalada antes) ate 1.27.1. Porte G pelo gatilho de migracao de protocolo.

## Prompt 3 — 2026-12-20 10:30

> sim, pode aplicar

**Intencao:** confirmar o plano (painel, bloco do CLAUDE.md, permissoes, estrutura de docs, statusline e `modelo.versao`).

## Prompt 4 — 2026-12-20 10:39

> instalei o pacote attr, corrija o commit 8489b30 registre a branch principal, se o conteúdo de @docs/assinaturas.tsv não for relevante remova-o, depois qual o próximo passo para geração do protocolo?

**Intencao:** dar trilha (`Prompt:`) ao commit 8489b30, declarar a branch principal, decidir o destino de `docs/assinaturas.tsv` e indicar o proximo passo da geracao do protocolo.

**Inferencias:** branch principal escolhida pelo solicitante: `develop` (gitflow), com `main` como producao e espelho do upstream. `docs/assinaturas.tsv` e o manifesto versionado da regra 54 e foi mantido. O commit 8489b30 nao estava no remoto, entao a correcao por `--amend` nao reescreve historico enviado.
