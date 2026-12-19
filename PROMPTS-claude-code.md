# Prompts para o Claude Code – Contador de pessoas CGE/AC

Use um prompt por etapa, na ordem. Rode as etapas 1 a 3 em modo de planejamento (Shift+Tab),
para o Claude só ler e escrever relatórios, sem alterar o código.

---

## Etapa 1 – Análise da arquitetura (branch cge/analise)

Leia o CLAUDE.md e o docs/PRD.md. Depois analise este repositório e crie docs/ANALISE.md com:
1. Estrutura de pastas e responsabilidade de cada módulo (backend, frontend, visão).
2. Fluxo de uma câmera: da leitura RTSP até a contagem gravada no banco, citando arquivos e funções.
3. Como funcionam as linhas direcionais e as zonas, e onde os contadores ficam armazenados.
4. Modelo de dados (tabelas SQLite e DuckDB) e o que é persistido em disco.
5. Autenticação e perfis (admin/viewer): onde estão definidos e como estender.
6. Variáveis de ambiente e configurações do docker compose.
7. Tudo que acessa a internet (downloads de modelos, telemetria, CDNs, atualizações).
Não altere nenhum código. Cite arquivo:linha em cada afirmação.

---

## Etapa 2 – Revisão de segurança (branch cge/seguranca)

Faça uma revisão de segurança do repositório e crie docs/SEGURANCA.md com uma tabela de achados
(ID, severidade, arquivo:linha, descrição, correção sugerida). Cubra:
1. Dependências vulneráveis: rode pip-audit no backend e pnpm audit no frontend.
2. Segredos no código ou no histórico: rode gitleaks (instale se precisar).
3. Análise estática: bandit no Python e semgrep com regras padrão.
4. Autenticação: segredo do JWT (tem valor padrão?), expiração, Argon2id, limite de login, CORS, ORIGIN.
5. Docker: container rodando como root, portas expostas, volumes, imagem base.
6. Privacidade (LGPD): qualquer ponto que grave vídeo, foto ou frame em disco
   (inclusive o upload de vídeo para processamento em lote e os streams MJPEG). Como desativar.
7. Saídas de rede: confirme que nada sai da rede interna em operação.
8. Credenciais das câmeras RTSP: como são guardadas (texto puro ou cifradas).
Ao final, liste o que precisa ser corrigido ANTES de ligar o sistema na rede da CGE.
Não corrija nada ainda: só o relatório.

Depois, rode também o comando /security-review e acrescente ao relatório o que for novo.

---

## Etapa 3 – Comparação com o PRD (branch cge/analise)

Compare o código com o docs/PRD.md e crie docs/GAP-PRD.md com uma tabela:
requisito (RF01–RF15 e cada RNF da seção 6) | situação (atende / parcial / não atende) |
evidência (arquivo:linha) | o que falta | esforço estimado (P/M/G).
Dê atenção especial a:
- ocupação consolidada das 3 entradas (entradas menos saídas, somando câmeras);
- zeramento diário e ajuste manual com auditoria;
- relatório de passagem de turno e exportação em PDF;
- perfis vigilante e operador;
- contagem por andar (verifique se o modelo de zonas/linhas permite agrupar por andar);
- funcionamento só com CPU e uso de YOLOX.
Termine com uma proposta de ordem de implementação para o MVP (Fase 1 do PRD).

---

## Etapa 4 – Subir localmente

Me ajude a subir o projeto localmente com docker compose no WSL2.
1. Crie um .env a partir do exemplo, com segredos fortes gerados localmente, e garanta que .env está no .gitignore.
2. Configure ORIGIN para o endereço que vou usar no navegador.
3. Aplique as correções críticas do docs/SEGURANCA.md que impedem um teste seguro (mostre o plano antes).
4. Suba com docker compose up --build e confira os logs até a aplicação responder em localhost:3000 e a API em localhost:8000/api/docs.
5. Configure o modelo YOLOX (nano ou o menor disponível) para rodar só em CPU.
Ao final, registre os comandos usados em docs/INSTALACAO.md.

---

## Etapa 5 – Primeiro teste

Prepare o primeiro teste e registre em docs/TESTE-01.md:
1. Teste A, com vídeo gravado: use o processamento em lote com um vídeo público de pessoas
   passando por uma porta, desenhe uma linha direcional e compare a contagem com a minha contagem manual.
2. Teste B, com 1 câmera real via RTSP: cadastrar, desenhar a linha da entrada, rodar 30 minutos.
3. Durante os testes, colete CPU, memória e quadros por segundo (docker stats) e anote.
4. Modelo de tabela para eu preencher: horário | entradas (manual) | entradas (sistema) |
   saídas (manual) | saídas (sistema) | erro %.
5. Conclusão: o que passou e o que não passou, conforme os critérios da seção 9 do PRD.
