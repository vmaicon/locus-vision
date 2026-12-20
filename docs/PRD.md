# PRD – Contagem de pessoas por câmeras IP (CGE/AC)

Rascunho v0.1 · 19 de dez. de 2026 · @Maicon Vasconcelos de Araújo

## 1. Contexto e problema

A equipe de segurança predial da CGE/AC precisa saber, ao final do expediente e na troca de guarda, quantas pessoas ainda estão no prédio. O sistema vai contar automaticamente quem entra e quem sai pelas 3 entradas, usando as câmeras IP já instaladas, e mostrar a ocupação estimada em tempo real.

A ocupação é calculada assim: total de entradas menos total de saídas nas 3 entradas, contando desde o último zeramento diário.

Premissas definidas:

- **Contagem anônima:** o sistema detecta pessoas, mas não identifica quem é. Não há reconhecimento facial.
- **Sem gravação:** as imagens são processadas e descartadas. Só os números e os horários são armazenados.
- **Uso interno:** a solução roda na rede da CGE, sem nuvem.
- **Hardware:** começa num mini-PC sem GPU, que já recebe a rede das câmeras, e depois migra para um servidor sem GPU.
- **Base de código:** a solução parte de um fork do Locus Vision, mantido inicialmente na conta GitHub do Maicon. Se passar nos testes e for aprovado pela diretoria, o repositório é transferido para a CGE.

## 2. Objetivos e métricas de sucesso

O sucesso se mede pela diferença entre a ocupação mostrada no painel e a conferência física feita pela ronda no fim do expediente. As metas abaixo são propostas iniciais e serão confirmadas no período de teste.

| Objetivo | Métrica | Meta proposta |
| --- | --- | --- |
| Informar quantas pessoas restam no fim do expediente | Diferença entre o painel e a ronda | A definir no teste (pendência 12) |
| Contar com precisão em cada entrada | Erro em relação a uma contagem manual de 30 min | Até 5% |
| Atualizar o painel em tempo real | Tempo entre a passagem e a atualização | Até 5 s |
| Funcionar durante todo o expediente | Tempo com as 3 câmeras processando | 99% ou mais |

## 3. Escopo

A primeira versão cobre a contagem nas 3 entradas, a ocupação consolidada do prédio, o painel, a passagem de turno e os relatórios. Fica de fora tudo o que identifica pessoas ou guarda imagens.

**Dentro do escopo**

- Contagem de entradas e saídas em cada uma das 3 entradas
- Ocupação consolidada do prédio, com zeramento diário e ajuste manual
- Painel em tempo real, inclusive em modo TV
- Relatório de passagem de turno
- Histórico por hora, dia e mês, com exportação em CSV e PDF
- Contagem por andar
- Alertas de lotação máxima e de câmera fora do ar
- Perfis de acesso: administrador, vigilante e operador

**Fora do escopo**

- Reconhecimento facial ou qualquer forma de identificar a pessoa
- Gravação de vídeo ou de fotos
- Contagem por sala
- Integração com catracas ou controle de acesso (pode entrar numa fase futura)
- Acesso de fora da rede interna da CGE

## 4. Usuários e perfis de acesso

São três perfis. A divisão exata entre vigilante e operador ainda precisa ser confirmada (pendência 12).

| Perfil | Quem usa | O que pode fazer |
| --- | --- | --- |
| Administrador | TI ou gestão da segurança | Cadastrar câmeras, desenhar as linhas de contagem, gerenciar usuários, definir lotação e horário de zeramento, ver todos os relatórios e o log de auditoria |
| Vigilante | Equipe de segurança predial | Ver o painel, registrar a passagem de turno, ajustar a ocupação após a ronda (com justificativa obrigatória) |
| Operador | Equipe de monitoramento ou apoio | Ver o painel e os relatórios e exportar dados, sem alterar contagens nem configurações |

## 5. Requisitos funcionais

Os requisitos estão divididos entre essenciais, que entram no MVP, e desejáveis, que ficam para depois.

**Câmeras e configuração (essencial)**

- **RF01** – Cadastrar câmeras por RTSP ou ONVIF, testar a conexão e mostrar se cada uma está online ou offline.
- **RF02** – Desenhar sobre a imagem ao vivo uma linha virtual em cada entrada e definir qual sentido é entrada e qual é saída. A imagem aparece só durante a configuração e não é gravada.
- **RF03** – Associar uma ou mais câmeras a cada entrada.

**Contagem e ocupação (essencial)**

- **RF04** – Contar apenas pessoas que cruzam a linha, separando entrada e saída.
- **RF05** – Calcular a ocupação do prédio somando as 3 entradas desde o último zeramento. Se o resultado ficar negativo, mostrar 0 e emitir um alerta de inconsistência.
- **RF06** – Zerar a ocupação automaticamente todo dia, num horário configurável (por exemplo, de madrugada).
- **RF07** – Permitir ajuste manual da ocupação, por exemplo quando a ronda confirma que o prédio está vazio, registrando o motivo, o usuário e o horário.

**Painel e alertas (essencial)**

- **RF08** – Painel em tempo real com a ocupação atual, as entradas e saídas de cada entrada e o status das câmeras, com modo TV em tela cheia.
- **RF09** – Alertas no painel quando a lotação máxima configurada for atingida e quando uma câmera cair.

**Passagem de turno (essencial)**

- **RF10** – Relatório de passagem de turno com: ocupação naquele momento, entradas e saídas do turno, ajustes feitos, períodos com câmera fora do ar, quem entregou e quem recebeu o turno.

**Relatórios (essencial)**

- **RF11** – Histórico por hora, dia e mês, com o horário de pico, e exportação em CSV e PDF.

**Acesso e auditoria (essencial)**

- **RF12** – Login com os perfis da seção 4 e log de auditoria de ajustes, configurações e acessos.

**Desejáveis (fase futura)**

- **RF13** – Alertas por e-mail ou Telegram.
- **RF14** – API para integração com outros sistemas da CGE.
- **RF15** – Mapa de calor de circulação nas entradas.

## 6. Requisitos não funcionais

O sistema roda só na rede interna, só com CPU e sem guardar imagens. Esses três pontos orientam as demais escolhas.

| Tema | Requisito |
| --- | --- |
| Privacidade (LGPD) | Nenhum vídeo ou foto é gravado: os quadros são processados em memória e descartados. Não há reconhecimento facial. Ficam armazenados só contagens e horários. A visualização ao vivo da imagem fica restrita ao administrador, durante a configuração. Validar com o encarregado de dados (DPO) da CGE. |
| Execução local | Tudo roda na rede interna, sem nuvem e sem depender de internet. |
| Hardware | Fase 1 num mini-PC e fase 2 num servidor, ambos sem GPU. Usar um modelo leve (versão nano, quantizado em INT8). Estimativa a validar: de 5 a 10 quadros por segundo por câmera bastam para pessoas caminhando. |
| Desempenho | Processar as 3 câmeras ao mesmo tempo e atualizar o painel em até 5 s. |
| Disponibilidade | Reiniciar sozinho após falha ou queda de energia sem perder a contagem do dia, que fica gravada em banco. Relógio sincronizado por NTP. Recomenda-se um nobreak no mini-PC. |
| Segurança | HTTPS na rede interna, senhas fortes, credenciais das câmeras guardadas cifradas e log de auditoria. |
| Licenciamento | Código aberto com licença permissiva (MIT ou Apache). Evitar componentes AGPL, como os pesos YOLO da Ultralytics, e preferir o YOLOX (Apache-2.0). |
| Portabilidade | Instalação por Docker Compose, com backup e restauração para migrar do mini-PC ao servidor sem reconfigurar. |

## 7. Arquitetura proposta

Todo o processamento acontece no mini-PC, dentro da rede interna. As imagens não saem dele e não são gravadas.

*Diagram: As imagens ficam no mini-PC; só as contagens são guardadas (Arquitetura · 3 câmeras, mini-PC e painel)*

Cada câmera envia o vídeo por RTSP. O mini-PC detecta e acompanha as pessoas, registra cada passagem pela linha e grava apenas o número e o horário. O painel web lê esses dados. Na fase 3, o mesmo conjunto (Docker) migra para o servidor sem GPU.

## 8. Solução base: Locus Vision e lacunas

A solução parte de um fork do [Locus Vision](https://github.com/Kongesque/locus-vision) mantido inicialmente na conta GitHub do Maicon. Se passar no teste da seção 9 e for aprovado pela diretoria, o repositório é transferido para a CGE. É uma plataforma aberta (licença MIT) e local, que já faz contagem por linha direcional com várias câmeras RTSP. As lacunas que restam são as regras de negócio da segurança predial.

| Requisito | Situação no Locus Vision | Ação |
| --- | --- | --- |
| Várias câmeras RTSP/ONVIF | Atende | Nenhuma |
| Linha direcional de entrada e saída | Atende (A→B, B→A) | Nenhuma |
| Ocupação consolidada das 3 entradas | Não confirmado | Verificar no teste; provavelmente desenvolver |
| Zeramento diário e ajuste manual | Não descrito | Desenvolver |
| Relatório de passagem de turno | Não descrito | Desenvolver |
| Histórico, horário de pico e exportação | Atende CSV/JSON | Desenvolver o PDF |
| Alerta de lotação | Listado como alerta de capacidade | Verificar se vale para o prédio todo |
| Perfis de acesso | Tem admin e visualizador | Criar os perfis vigilante e operador |
| Auditoria de ajustes | Não descrito | Desenvolver |
| Funcionamento só com CPU | Roda em CPU (há testes em Raspberry Pi 5) | Medir no mini-PC |
| Licença | MIT; os pesos YOLO da Ultralytics são AGPL | Usar YOLOX |

Pontos de atenção: o projeto está em beta (v0.1.0-beta.1), tem poucos contribuidores e usa SvelteKit no frontend e FastAPI no backend. Por isso as adaptações ficam no fork, sem depender do mantenedor original.

Plano B (contingência): se o fork reprovar no teste, desenvolver a solução do zero com [Roboflow Supervision](https://supervision.roboflow.com/latest/detection/tools/line_zone) (licença MIT) para a contagem, FastAPI e um painel web, usando o Locus Vision como referência de arquitetura.

## 9. Período de teste (prova de conceito)

O teste dura 2 semanas no mini-PC, com as 3 câmeras reais. Ele valida a precisão e o desempenho do fork e responde às pendências de pico de fluxo e de margem de erro.

1. Criar o fork do Locus Vision na conta GitHub do Maicon e instalá-lo no mini-PC via Docker.
2. Conectar as 3 câmeras e desenhar a linha de contagem de cada entrada.
3. Fazer uma contagem manual de 30 minutos em cada entrada, em três horários (abertura, almoço e saída), e comparar com o sistema.
4. Medir o uso de CPU e memória e os quadros por segundo com as 3 câmeras ligadas.
5. Registrar o pico de fluxo por entrada, em pessoas por minuto.
6. Durante 5 dias úteis, comparar a ocupação do painel no fim do expediente com a contagem da ronda.

**Critérios de aprovação**

- Erro de até 5% por entrada em relação à contagem manual
- Diferença no fim do expediente dentro da margem que a segurança aceitar
- CPU abaixo de 80% com as 3 câmeras ligadas
- Nenhuma interrupção sem recuperação automática em 5 dias úteis
- Desempenho adequado também à noite e com contraluz

## 10. Riscos e mitigações

O maior risco é o erro se acumular ao longo do dia: como a ocupação é entradas menos saídas, cada falha de contagem pesa justamente no número do fim do expediente.

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Erro acumulado ao longo do dia | Ocupação final distorcida | Zeramento diário, ajuste manual após a ronda e painel mostrando o valor como “estimado” |
| Acessos sem câmera (garagem, saída de emergência, porta de serviço) | A ocupação nunca fecha | Mapear todos os acessos e cobrir com câmera ou registrar manualmente |
| Câmeras inclinadas | Pessoas em grupo ficam escondidas e deixam de ser contadas | Reposicionar ou instalar uma câmera de cima para baixo sobre cada entrada |
| Pouca luz à noite ou contraluz | Menos precisão justamente no fim do expediente | Testar nesse horário; usar o infravermelho da câmera |
| Mini-PC sem GPU insuficiente | Quadros perdidos e passagens não contadas | Modelo INT8, menor resolução e uso do substream da câmera |
| Projeto base em beta e com mantenedor único | Falta de atualizações | Fork na conta do Maicon durante os testes, transferido para a CGE após aprovação, e plano B (seção 8) |
| Queda de energia ou de rede | Perda de contagem | Nobreak e contagem gravada em banco |
| Servidores percebendo o sistema como vigilância | Resistência ao uso | Comunicar que o sistema não identifica pessoas nem grava imagens |

## 11. Fases de entrega

São quatro fases, e cada uma só começa depois que a anterior é aprovada. As durações serão definidas quando prazo e orçamento estiverem fechados.

1. **Fase 0 – Prova de conceito (2 semanas):** criação do fork na conta GitHub do Maicon, teste da seção 9 e apresentação dos resultados à diretoria. Com a aprovação, o repositório é transferido para a CGE; se o teste reprovar, entra o plano B.
2. **Fase 1 – MVP no mini-PC:** desenvolvimento das lacunas (ocupação consolidada, zeramento, ajuste manual, passagem de turno, perfis, PDF e auditoria).
3. **Fase 2 – Operação assistida (30 dias):** uso real pela segurança, com comparação diária com a ronda e ajuste fino das linhas de contagem.
4. **Fase 3 – Servidor e melhorias:** migração para o servidor sem GPU e itens desejáveis (alertas por e-mail ou Telegram, API, mapa de calor).

## 12. Pendências e perguntas em aberto

As 4 primeiras pendências precisam ser resolvidas antes da prova de conceito.

- [ ] Marca, modelo e resolução das câmeras, e se suportam RTSP e ONVIF
- [ ] Posição de cada câmera (de cima para baixo ou inclinada), de preferência com uma foto da vista de cada uma
- [ ] Se existem outros acessos além das 3 entradas (garagem, saída de emergência, carga e descarga)
- [ ] Configuração do mini-PC (processador e memória)
- [ ] Horários do expediente e das trocas de guarda
- [ ] Diferença de permissões entre vigilante e operador
- [ ] Onde o painel será exibido (computador da portaria, TV, celular na rede interna)
- [ ] Lotação máxima do prédio, para o alerta
- [ ] Margem de erro aceitável na ocupação do fim do expediente
- [ ] Pico de fluxo por entrada (medir no teste)
- [ ] Validação com o encarregado de dados (LGPD) e com a TI da CGE
- [ ] Configuração do servidor futuro
- [ ] Aprovação da diretoria e repositório (ou organização) da CGE no GitHub para receber o fork
- [ ] Prazo e orçamento
