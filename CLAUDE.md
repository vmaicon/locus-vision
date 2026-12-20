# CLAUDE.md – Contador de pessoas CGE/AC (fork do Locus Vision)

<!-- ai-team:roteamento inicio -->
## Entrada das solicitacoes (plugin ai-team)

Toda solicitacao que nao comeca por `/` e lida como `/ai-team <solicitacao>`: antes de qualquer outra acao, invoque a skill `ai-team:tech-lead` com o texto literal da solicitacao como argumento; ela assume a persona do Tech Lead nesta sessao e abre a demanda (regras 44 e 49 do protocolo do pacote ai_team).

- Com a demanda ja aberta pelo Tech Lead, resposta a pergunta dele ou ajuste da mesma demanda segue nela; pedido novo abre outra demanda pelo mesmo caminho.
- Protocolo: base do plugin ai-team (protocolo/AGENTS.md dentro do plugin) + `AGENTS.adaptacoes.md` do projeto (a adaptacao prevalece na regra que cita).
- Pedido que comeca por `/` segue como digitado; invocacao direta e admitida so para QA Expert, UX Expert e Business Analyst (regra 44).
- Bloco mantido pelo plugin ai-team (`alinhar-instrucoes.sh`, no inicio da sessao): editar fora dos marcadores.
<!-- ai-team:roteamento fim -->

## Contexto
Este repositório é um fork de https://github.com/Kongesque/locus-vision mantido por Maicon.
Objetivo: contar entradas e saídas de pessoas nas 3 entradas do prédio da CGE/AC por câmeras IP,
para a equipe de segurança predial saber quantas pessoas ainda estão no prédio no fim do expediente
e na troca de guarda.

A especificação completa está em `docs/PRD.md`. Leia antes de propor qualquer mudança.

## Premissas que não podem ser quebradas
- Contagem anônima: nada de reconhecimento facial nem de identificar pessoas.
- Não gravar vídeo nem fotos. Os quadros são processados em memória e descartados.
  Só contagens e horários vão para o banco.
- Tudo roda local, na rede interna, sem nuvem, sem telemetria e sem depender de internet em produção.
- Hardware sem GPU (mini-PC agora, servidor depois): só CPU.
- Licenças permissivas (MIT/Apache). Não adicionar dependências AGPL.
  Preferir pesos YOLOX (Apache-2.0) aos pesos YOLO da Ultralytics (AGPL).

## Stack (herdada do upstream)
- Frontend: SvelteKit 5 + TypeScript + Tailwind
- Backend: FastAPI (Python 3.11–3.12), SQLite + DuckDB
- Visão: ONNX Runtime, OpenCV, ByteTrack
- Execução: `docker compose up --build`

## Regras de trabalho
- Nunca fazer push para o upstream. O remoto `origin` é o fork do Maicon.
- Trabalhar em branches: `cge/analise`, `cge/seguranca`, `cge/<funcionalidade>`.
  A branch `main` fica espelhando o upstream.
- Não commitar segredos (.env, credenciais de câmera, chaves JWT).
- Toda análise gera um arquivo em `docs/` (ANALISE.md, SEGURANCA.md, GAP-PRD.md, TESTE-01.md).
- Antes de alterar código, apresentar um plano e esperar aprovação.
- Citar arquivo e linha ao afirmar algo sobre o código.
- Documentação e mensagens em português do Brasil.
