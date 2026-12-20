# Análise da arquitetura – Contador de pessoas CGE/AC

Etapa 1 do `docs/PROMPTS-claude-code.md` · branch `cge/analise` · base: commit `9a5976f` (upstream Locus Vision v0.1.0-beta.1)
Data: 19/12/2026

Este documento descreve o código como ele está hoje, sem nenhuma alteração. Toda afirmação cita `arquivo:linha`.
Observações que interessam às Etapas 2 (segurança) e 3 (GAP-PRD) estão marcadas com **⚠** e reunidas na seção 8.

---

## 1. Estrutura de pastas e responsabilidades

| Pasta / arquivo | Camada | Responsabilidade |
| --- | --- | --- |
| `backend/main.py` | Backend | App FastAPI: inicializa banco e workers no `lifespan` (`backend/main.py:40-65`), configura CORS (`backend/main.py:78-85`) e monta os routers (`backend/main.py:88-98`). |
| `backend/config.py` | Backend | Configurações via `pydantic-settings` com prefixo `LOCUS_` (`backend/config.py:13-46`) e geração do segredo JWT (`backend/config.py:52-78`). |
| `backend/database.py` | Backend | Conexão SQLite assíncrona (`aiosqlite`), criação de tabelas e migrações simples (`backend/database.py:8-145`). |
| `backend/auth.py` | Backend | Hash Argon2id e emissão/validação de JWT (`backend/auth.py:14-94`). |
| `backend/models.py` | Backend | Schemas Pydantic de entrada e saída (usuários, câmeras, tarefas de vídeo). |
| `backend/routers/` | Backend (API) | Endpoints REST: `auth`, `settings` (usuários e admin), `cameras`, `livestream` (MJPEG + SSE), `video_processing` (lote), `analytics`, `models`, `system`, `metrics`. |
| `backend/services/video_capture.py` | Visão | Leitura de RTSP/HTTP por subprocesso FFmpeg e de webcam/arquivo por OpenCV (`backend/services/video_capture.py:205-223`). |
| `backend/services/onnx_detector.py` | Visão | Detector ONNX Runtime/TFLite, pré e pós-processamento no formato YOLOv8/11 (`backend/services/onnx_detector.py:115-212`) e cache de detectores (`backend/services/onnx_detector.py:508-554`). |
| `backend/services/analytics_engine.py` | Visão | Rastreamento ByteTrack, zonas poligonais, linhas direcionais, alertas e desenho das anotações (`backend/services/analytics_engine.py:44-468`). |
| `backend/services/livestream_manager.py` | Visão / orquestração | Uma thread por câmera: captura → inferência → eventos → DuckDB/SQLite → MJPEG/SSE (`backend/services/livestream_manager.py:163-381`). |
| `backend/services/job_queue.py` | Visão (lote) | Fila de vídeos enviados por upload, processados um por vez (`backend/services/job_queue.py:1-7`, `:246-437`). |
| `backend/services/duckdb_client.py` | Dados | Tabelas analíticas DuckDB e inserções em lote (`backend/services/duckdb_client.py:11-89`). |
| `backend/services/downsampler.py`, `archiver.py` | Dados | Agregação por hora (`backend/services/downsampler.py:47-67`) e arquivamento em Parquet após 30 dias (`backend/services/archiver.py:51-101`). |
| `backend/services/model_manager.py` | Visão | Catálogo de modelos, detecção de hardware e download de pesos (`backend/services/model_manager.py:28-104`, `:340-376`). |
| `backend/services/metrics_collector.py` | Observabilidade | CPU, memória e FPS por câmera, expostos em `/api/system/*` e `/api/metrics`. |
| `backend/services/discovery_service.py` | Câmeras | Descoberta de webcams locais (V4L2) e câmeras ONVIF por WS-Discovery (`backend/services/discovery_service.py:68-184`). |
| `backend/tests/` | Testes | Pytest do backend (auth, câmeras, motor de análise, captura, RTSP etc.). |
| `src/hooks.server.ts` | Frontend (servidor) | Guarda de autenticação: lê o cookie `access_token`, consulta `/api/auth/me` e renova o token (`src/hooks.server.ts:8-115`). |
| `src/lib/api.ts`, `src/lib/server/api.ts` | Frontend | Cliente HTTP. **No navegador, as chamadas vão direto para `:8000`** (`src/lib/api.ts:1-8`). No servidor, usam `LOCUS_API_URL` (`src/lib/server/api.ts:4`). |
| `src/routes/(app)/` | Frontend | Páginas autenticadas: início, `livestream`, `create/[taskId]` (desenho de zonas e linhas), `video-analytics`, `analytics`, `settings`, `system`. |
| `src/routes/(auth)/` | Frontend | `login`, `signup`, `get-started` (primeiro admin) e `logout`. |
| `src/lib/components/create/` | Frontend | Canvas de desenho (`drawing-canvas.svelte`) e painel de ferramentas (`tools-panel.svelte`). |
| `Dockerfile`, `docker-compose.yml`, `docker-entrypoint.sh` | Infra | Imagem única com backend (uvicorn :8000) e frontend (adapter-node :3000) (`Dockerfile:60-66`). |

---

## 2. Fluxo de uma câmera: da leitura RTSP à contagem gravada

### 2.1 Cadastro e configuração
1. O frontend cria a câmera com `POST /api/cameras` (`src/lib/components/livestream/add-camera.svelte:142`). O backend grava a câmera com `status='draft'` e a URL RTSP **em texto puro** na coluna `url` (`backend/routers/cameras.py:180-209`, `backend/database.py:76-90`).
2. Na tela `create/[taskId]`, o administrador desenha zonas e linhas sobre a pré-visualização (`/api/cameras/{id}/preview-stream`, `backend/routers/cameras.py:97-151`). Depois salva com `PUT /api/cameras/{id}`, enviando `zones` (JSON em texto, coordenadas normalizadas de 0 a 1), `classes`, `model_name`, `fps`, `confidence_threshold` e `status='active'` (`src/routes/(app)/create/[taskId]/+page.svelte:236-260`, `backend/routers/cameras.py:212-242`).

### 2.2 Início do processamento
3. **O processamento só começa quando algum cliente abre o vídeo ou os eventos da câmera.** `GET /api/livestream/{id}/video` e `GET /api/livestream/{id}/events` chamam `livestream_manager.get_or_create_stream(...)` (`backend/routers/livestream.py:56-105`). Não há outro ponto do código que inicie streams (únicas chamadas: `backend/routers/livestream.py:63` e `:89`), e o `lifespan` não inicia câmeras (`backend/main.py:40-57`). ⚠
4. `_load_camera_config` lê a câmera no SQLite e converte `zones` e `classes` de JSON (`backend/routers/livestream.py:21-53`).
5. `StreamContext.__init__` cria um `AnalyticsEngine` em modo `live` (`backend/services/livestream_manager.py:66-73`), e `start()` abre uma thread daemon com `_capture_loop` (`backend/services/livestream_manager.py:99-103`).

### 2.3 Laço por quadro (`_capture_loop`, `backend/services/livestream_manager.py:163-381`)
6. **Captura:** `create_video_capture` usa `FFmpegCapture` para URLs `rtsp://`/`http(s)://` (`backend/services/video_capture.py:218-221`), com `-rtsp_transport tcp` (`backend/services/video_capture.py:77`). Se a fonte não abre, a câmera cai num feed fictício (`backend/services/livestream_manager.py:167-171`, `:383-418`). Se a leitura falha, reconecta após 1 s (`backend/services/livestream_manager.py:185-191`).
7. **Detecção de movimento:** o quadro é reduzido para 640 px e passa por MOG2. Se houver menos de 500 pixels em movimento, o resultado anterior é reaproveitado sem inferência (`backend/services/analytics_engine.py:169-182`).
8. **Inferência:** `detector.get_detections` faz letterbox, normaliza para 0–1, executa a sessão ONNX e aplica NMS (`backend/services/onnx_detector.py:135-212`). Os providers são CUDA, depois CoreML e, por fim, CPU (`backend/services/onnx_detector.py:121-125`).
9. **Rastreamento:** `sv.ByteTrack` atribui `track_id` (`backend/services/analytics_engine.py:73-77`, `:186`).
10. **Zonas e linhas:** para cada track, calcula o centro da caixa e verifica polígonos e cruzamento de linhas (seção 3) (`backend/services/analytics_engine.py:203-337`).
11. **Anotação:** `draw_annotations` desenha caixas e contagens no próprio quadro (`backend/services/analytics_engine.py:371-445`, chamado em `backend/services/livestream_manager.py:203`).
12. **Persistência:** os eventos `zone_events`, `line_events` e `track_events` entram em buffers (`backend/services/livestream_manager.py:207-218`) e são gravados no DuckDB a cada 5 s (`backend/services/livestream_manager.py:221-223`, `:113-124`). Os eventos legíveis ("Person crossed…") vão para a tabela SQLite `livestream_events` (`backend/services/livestream_manager.py:126-142`, `:367-371`).
13. **Saída ao vivo:** o quadro anotado é codificado em JPEG e enviado às filas MJPEG (`backend/services/livestream_manager.py:225-231`). Os eventos SSE (`line_cross`, `zone_update`, alertas) vão às filas de eventos (`backend/services/livestream_manager.py:336-374`).
14. **Taxa:** o laço dorme para respeitar o `fps` da câmera (padrão 24, `backend/database.py:83`) (`backend/services/livestream_manager.py:376-379`).

```mermaid
sequenceDiagram
    participant UI as Navegador (SvelteKit)
    participant API as FastAPI :8000
    participant LM as LivestreamManager / StreamContext
    participant CAP as FFmpegCapture (RTSP)
    participant AE as AnalyticsEngine (ONNX + ByteTrack)
    participant DUCK as DuckDB (locus_active.duckdb)
    participant SQL as SQLite (locusvision.db)

    UI->>API: GET /api/livestream/{id}/events (ou /video)
    API->>SQL: SELECT * FROM cameras WHERE id=?
    API->>LM: get_or_create_stream(zones, classes, model, fps)
    LM->>CAP: create_video_capture(url)
    loop cada quadro (thread daemon)
        CAP-->>LM: frame (numpy, em memória)
        LM->>AE: process_frame(frame)
        AE-->>LM: boxes, line_events, zone_events, track_events
        LM->>LM: draw_annotations + imencode JPEG
        LM-->>UI: MJPEG (quadro anotado) / SSE (line_cross, zone_update)
        LM->>DUCK: a cada 5 s: INSERT line_events / zone_events / object_tracks
        LM->>SQL: INSERT livestream_events (mensagens do feed)
    end
```

### 2.4 Processamento em lote (upload de vídeo)
- `POST /api/video/{task_id}/process` grava o vídeo enviado em `data/videos/input_{id}.mp4` (`backend/routers/video_processing.py:17-55`). O `job_queue` processa o arquivo (`backend/services/job_queue.py:246-437`): salva uma miniatura JPEG (`backend/services/job_queue.py:291-295`), escreve um MP4 anotado (`backend/services/job_queue.py:301-302`, `:342`), transcodifica com ffmpeg (`backend/services/job_queue.py:45-92`) e grava `data_{id}.json` (`backend/services/job_queue.py:416-418`). Só o vídeo de entrada é apagado ao final (`backend/services/job_queue.py:420-421`). ⚠ LGPD

---

## 3. Linhas direcionais e zonas

### 3.1 Formato
- No frontend, uma zona é `{id, points, type: 'polygon' | 'line', name, classes, color?, direction?: 'both' | 'in' | 'out'}` (`src/lib/components/create/drawing-canvas.svelte:8-15`). Os pontos são normalizados de 0 a 1 antes de salvar (`src/routes/(app)/create/[taskId]/+page.svelte:236-243`).
- No backend, `set_zones` converte as zonas em `ParsedZone` (`backend/services/analytics_engine.py:99-118`, `:31-41`). Os campos lidos são `points`, `type`, `color`, `id`, `classes`, `direction` e `capacity` (padrão 100). **`name` é ignorado**, e os eventos usam o `id` da zona. Uma linha precisa de 2 pontos; um polígono, de 3 (`backend/services/analytics_engine.py:103-107`).
- O frontend não envia `capacity` (não há ocorrência em `src/`, apenas `capacity_warning` em `src/lib/components/livestream/activity-feed.svelte:80`). Então o limite é sempre 100.

### 3.2 Regra de cruzamento de linha
- A cada quadro, a engine compara o segmento entre os dois últimos centros do track (`track[-2]`, `track[-1]`) com o segmento da linha (primeiro e último ponto) (`backend/services/analytics_engine.py:274-280`). A interseção é testada pelo critério de orientação CCW (`backend/services/analytics_engine.py:49-56`).
- O sentido vem do sinal do produto vetorial entre o vetor da linha (do primeiro ao último ponto) e o ponto médio do movimento: positivo é `"in"` e negativo é `"out"` (`backend/services/analytics_engine.py:58-66`, `:281-282`). **Qual lado é "entrada" depende da ordem em que os pontos foram desenhados.** O canvas desenha os indicadores A/B com base nessa mesma ordem (`src/lib/components/create/drawing-canvas.svelte:193-210`).
- `direction` **não filtra a contagem.** Ele só gera o alerta `wrong_way` quando o sentido é oposto ao configurado, e o evento é registrado mesmo assim (`backend/services/analytics_engine.py:284-299`).
- O ponto usado é o **centro da caixa** (`backend/services/analytics_engine.py:217-219`), não o pé da pessoa. O histórico de cada track guarda até 30 pontos (`backend/services/analytics_engine.py:221-224`).

### 3.3 Zonas poligonais
- Pertencimento por `cv2.pointPolygonTest` do centro (`backend/services/analytics_engine.py:245-250`). Ele gera eventos `enter` e `exit` com tempo de permanência (`backend/services/analytics_engine.py:252-319`) e o alerta de lotação acima de 80% de `capacity` (`backend/services/analytics_engine.py:344-355`).

### 3.4 Onde ficam os contadores
| Contador | Onde | Persistente? |
| --- | --- | --- |
| `zone_counts` / `total_count` (exibido ao vivo) | Em memória: `zone_crossed_objects` e `crossed_objects` (`backend/services/analytics_engine.py:80-81`, `:357-361`), enviados por SSE `zone_update` (`backend/services/livestream_manager.py:349-356`) e lidos em `src/routes/(app)/livestream/[taskId]/+page.svelte:229-235` | **Não.** Além disso, o *garbage collector* remove tracks não vistos há 10 s desses conjuntos (`backend/services/analytics_engine.py:136-157`). Por isso, o valor ao vivo **não é acumulado no dia** ⚠ |
| Cruzamentos de linha com sentido | DuckDB `line_events(timestamp, camera_id, line_id, direction, track_id)` (`backend/services/duckdb_client.py:31-37`) | Sim. É a **única fonte persistente de entradas e saídas** |
| Entradas e saídas de polígono | DuckDB `zone_events` (`backend/services/duckdb_client.py:22-29`) | Sim |
| Feed de atividade | SQLite `livestream_events` (`backend/database.py:92-103`) | Sim, por 30 dias (`backend/services/archiver.py:85-93`) |
| Resultado de vídeo em lote | SQLite `video_tasks.total_count` e `zone_counts` (`backend/services/job_queue.py:212-227`) | Sim |

- Não existe agregação de `line_events` por entrada ou sentido nos endpoints. `/api/analytics/export` e `/api/analytics/peak-hours` consultam **apenas `zone_events`** (`backend/routers/analytics.py:29-50`, `:94-111`), e o downsampler também (`backend/services/downsampler.py:56-67`). ⚠ GAP

---

## 4. Modelo de dados e persistência em disco

### 4.1 SQLite: `settings.database_path` = `backend/data/locusvision.db` (`backend/config.py:26`)
| Tabela | Colunas principais | Referência |
| --- | --- | --- |
| `users` | `id`, `email` (único, case-insensitive), `name`, `password_hash`, `role` (padrão `'viewer'`), `is_active` | `backend/database.py:25-34` |
| `sessions` | `user_id`, `refresh_token_hash` (Argon2), `expires_at` | `backend/database.py:36-42` |
| `app_settings` | chave-valor: `allow_signup='false'`, `default_model='yolo11n'` | `backend/database.py:44-54` |
| `video_tasks` | `id`, `filename`, `status`, `progress`, `model_name`, `fps`, `zones`, `classes`, `total_count`, `zone_counts`, `error_message` | `backend/database.py:56-74` |
| `cameras` | `id`, `name`, `type`, **`url` (texto puro, pode conter usuário e senha RTSP)**, `device_id`, `model_name`, `fps`, `confidence_threshold`, `status`, `zones` (JSON), `classes` (JSON) | `backend/database.py:76-90` |
| `livestream_events` | `camera_id`, `type`, `message`, `zone`, `timestamp` | `backend/database.py:92-103` |

As migrações são feitas com `ALTER TABLE ADD COLUMN` condicionado a `PRAGMA table_info` (`backend/database.py:108-142`). Não há ferramenta de migração.

### 4.2 DuckDB: `data/locus_active.duckdb` (`backend/services/duckdb_client.py:12`)
| Tabela | Colunas | Referência |
| --- | --- | --- |
| `zone_events` | `timestamp`, `camera_id`, `zone_id`, `event_type` (`enter`/`exit`), `track_id`, `dwell_time` | `backend/services/duckdb_client.py:22-29` |
| `line_events` | `timestamp`, `camera_id`, `line_id`, `direction` (`in`/`out`/`unknown`), `track_id` | `backend/services/duckdb_client.py:31-37` |
| `object_tracks` | `timestamp`, `camera_id`, `track_id`, `class_id`, `x`, `y` (posição do centro em **cada quadro processado**) | `backend/services/duckdb_client.py:39-46` |
| `hourly_zone_stats` | criada uma vez (`CREATE TABLE IF NOT EXISTS ... AS SELECT`), sem atualização posterior | `backend/services/downsampler.py:56-67` |

O caminho do DuckDB é **relativo ao diretório de trabalho** (`data/...`), não ao `BASE_DIR`. No Docker, o diretório de trabalho é `/app/backend` (`Dockerfile:61`), então o arquivo fica dentro do volume.

### 4.3 O que vai para disco (volume `locusvision-data` → `/app/backend/data`, `docker-compose.yml:7-8`)
| Caminho | Conteúdo | Referência | Observação LGPD |
| --- | --- | --- | --- |
| `data/locusvision.db` | SQLite acima | `backend/config.py:26` | Contém URLs RTSP com credenciais ⚠ |
| `data/.jwt-secret` | segredo JWT gerado (permissão 0600) | `backend/config.py:57-70` | – |
| `data/locus_active.duckdb` | telemetria | `backend/services/duckdb_client.py:12` | `object_tracks` guarda trajetórias anônimas quadro a quadro ⚠ |
| `data/archives/*.parquet` | telemetria com mais de 30 dias, exportada antes de ser apagada do DuckDB | `backend/services/archiver.py:21`, `:61-83` | Os arquivos Parquet nunca são apagados ⚠ |
| `data/videos/input_*.mp4` | vídeo enviado no lote (apagado ao concluir) | `backend/routers/video_processing.py:42`, `backend/services/job_queue.py:420-421` | **Grava vídeo** ⚠ |
| `data/videos/output_*.mp4` | vídeo anotado resultante | `backend/services/job_queue.py:250-251`, `:383` | **Grava vídeo (mantido)** ⚠ |
| `data/videos/thumbnail_*.jpg` | quadro do meio do vídeo | `backend/services/job_queue.py:291-295` | **Grava foto** ⚠ |
| `data/videos/data_*.json` | dados analíticos do lote | `backend/services/job_queue.py:416-418` | – |
| `data/models/` | pesos ONNX/TFLite baixados ou enviados | `backend/services/onnx_detector.py:19-23` | – |
| `data/coco_classes.json` | rótulos COCO copiados no primeiro uso | `docker-entrypoint.sh:9-12` | – |

**Modo ao vivo:** os quadros RTSP ficam só em memória. São codificados em JPEG para o MJPEG (`backend/services/livestream_manager.py:225-231`) e para as pré-visualizações (`backend/routers/cameras.py:28-151`), **sem gravação em disco** (nenhum `imwrite` nem `VideoWriter` fora do `job_queue`). O MJPEG, porém, entrega a imagem ao vivo a **qualquer usuário autenticado** (seção 5). ⚠

---

## 5. Autenticação e perfis

### 5.1 Mecanismo
- **Hash:** Argon2id com `time_cost=2`, `memory_cost=19 MiB` e `parallelism=1` (`backend/config.py:21-23`, `backend/auth.py:14-36`). O hash é refeito no login se os parâmetros mudarem (`backend/routers/auth.py:218-224`).
- **JWT HS256:** o access token dura 15 min e leva `sub`, `role` e `type` (`backend/config.py:16-17`, `backend/auth.py:41-53`). O refresh token dura 7 dias (`backend/config.py:18`, `backend/auth.py:56-67`). O refresh é guardado como hash Argon2 em `sessions` e rotacionado a cada uso (`backend/routers/auth.py:231-237`, `:268-298`).
- **Segredo:** o valor padrão é `change-me-in-production...` (`backend/config.py:10`, `:15`). Se não for sobrescrito, um segredo aleatório é gerado e salvo em `data/.jwt-secret` (`backend/config.py:52-78`).
- **Limite de login:** em memória, por IP, com 5 tentativas a cada 300 s (`backend/routers/auth.py:31-50`, `:186-196`, `backend/config.py:43-44`).
- **Token aceito por header Bearer ou cookie `access_token`** (`backend/routers/auth.py:55-87`). O frontend grava os cookies como `httpOnly` e `sameSite=lax`, com `secure` só em HTTPS (`src/hooks.server.ts:43-58`).
- **Primeiro usuário:** o primeiro cadastro vira `admin`, e os seguintes viram `viewer` (`backend/routers/auth.py:145`). O cadastro público fica desligado por padrão (`backend/database.py:53`, `backend/routers/auth.py:141-143`).

### 5.2 Perfis `admin` / `viewer`: onde estão definidos
| Ponto | Referência |
| --- | --- |
| Valor padrão do papel no banco | `backend/database.py:30` |
| Validação dos papéis aceitos (`admin`, `viewer`) | `backend/models.py:85-93` |
| Dependência `_require_admin` | `backend/routers/settings.py:64-68` |
| Endpoints restritos ao admin: usuários, app-settings, apagar mídia | `backend/routers/settings.py:210-396` |
| Tipo no frontend | `src/app.d.ts:11` |
| Abas de admin e alternância binária admin↔viewer na UI | `src/routes/(app)/settings/+page.svelte:28-31`, `src/lib/components/settings/admin-tab.svelte:217-218` |

**Fora de `settings`, nenhum endpoint verifica o papel.** `video`, `livestream`, `cameras`, `system`, `analytics` e `models` exigem só um usuário autenticado (`backend/main.py:90-98`). Ou seja, um `viewer` pode cadastrar e apagar câmeras, alterar linhas, baixar e enviar modelos e ver o vídeo ao vivo. `/api/metrics` **não exige autenticação** (`backend/main.py:96`). ⚠

Também há **duas implementações** de "usuário atual": `get_current_user` (`backend/routers/auth.py:55-87`) e `_require_user` (`backend/routers/settings.py:32-61`).

### 5.3 Como estender (vigilante e operador)
1. Ampliar o validador de `RoleUpdate` (`backend/models.py:88-93`) e o tipo `role` em `src/app.d.ts:11`.
2. Criar uma dependência única `require_roles(*roles)` a partir de `get_current_user` (`backend/routers/auth.py:55`) e aplicá-la **por endpoint ou por router** em `backend/main.py:90-98`. Isso substitui o `authenticated` genérico e unifica com `_require_admin` (`backend/routers/settings.py:64`).
3. Trocar a alternância binária da UI (`src/lib/components/settings/admin-tab.svelte:217-218`) por um seletor de papel, e esconder menus e ações por papel em `src/routes/(app)/` (hoje só `settings` verifica `role`: `src/routes/(app)/settings/+page.server.ts:11`).
4. Os novos endpoints de ajuste manual e de passagem de turno precisam do papel `vigilante` e de registro de auditoria. **Não existe tabela de auditoria** (seção 4.1).

---

## 6. Variáveis de ambiente e docker compose

### 6.1 Backend (`pydantic-settings`, prefixo `LOCUS_`, `backend/config.py:46`)
| Variável | Padrão | Referência |
| --- | --- | --- |
| `LOCUS_JWT_SECRET` | `change-me-in-production-...`, substituído pelo arquivo `data/.jwt-secret` | `backend/config.py:10`, `:15`, `:52-78` |
| `LOCUS_JWT_ALGORITHM` | `HS256` | `backend/config.py:16` |
| `LOCUS_ACCESS_TOKEN_EXPIRE_MINUTES` / `LOCUS_REFRESH_TOKEN_EXPIRE_DAYS` | 15 / 7 | `backend/config.py:17-18` |
| `LOCUS_ARGON2_TIME_COST` / `_MEMORY_COST` / `_PARALLELISM` | 2 / 19456 / 1 | `backend/config.py:21-23` |
| `LOCUS_DATABASE_PATH` | `backend/data/locusvision.db` | `backend/config.py:26` |
| `LOCUS_APP_NAME` | `LocusVision` | `backend/config.py:29` |
| `LOCUS_CORS_ORIGINS` | `localhost:5173/4173/3000` | `backend/config.py:30-34` |
| `LOCUS_CORS_ORIGIN_REGEX` | qualquer IP privado (10/8, 172.16/12, 192.168/16) e `*.local` | `backend/config.py:35-40` |
| `LOCUS_LOGIN_MAX_ATTEMPTS` / `LOCUS_LOGIN_LOCKOUT_SECONDS` | 5 / 300 | `backend/config.py:43-44` |
| `LOCUS_MAX_VIDEO_UPLOAD_BYTES` | 10 GiB | `backend/routers/video_processing.py:19` |
| `FFMPEG_TRANSCODE_TIMEOUT_SECONDS` | 900 | `backend/services/job_queue.py:25` |

O `env_file=".env"` é relativo ao diretório de trabalho do backend (`backend/config.py:46`). No container, esse diretório é `/app/backend` (`Dockerfile:61`), e o `.env` da raiz do repositório **não é copiado** para a imagem (`Dockerfile:36-40`). O compose também não declara `env_file`. Por isso, variáveis `LOCUS_*` só chegam ao container se forem listadas em `environment:` (`docker-compose.yml:14-19`). ⚠ Etapa 4

### 6.2 Frontend
| Variável | Padrão | Referência |
| --- | --- | --- |
| `ORIGIN` | `http://localhost:3000` (proteção CSRF de formulários do SvelteKit) | `docker-compose.yml:19`, `Dockerfile:63`, `.env.example:6-8` |
| `PORT` | 3000 | `docker-compose.yml:18` |
| `LOCUS_API_URL` | `http://127.0.0.1:8000` (chamadas feitas pelo servidor SvelteKit) | `src/lib/server/api.ts:4`, `.env.example:10-11` |

### 6.3 docker compose (`docker-compose.yml:1-23`)
- Um único serviço `locusvision`, com build local (`docker-compose.yml:2-3`).
- **Portas 8000 e 3000 publicadas em todas as interfaces** (`docker-compose.yml:4-6`). A porta 8000 precisa ficar acessível ao navegador, porque o cliente chama a API direto (`src/lib/api.ts:1-4`).
- Volume nomeado para `/app/backend/data` e **bind de `/dev` inteiro** (`docker-compose.yml:7-9`), com regra de cgroup para V4L2 e grupo `video` (`docker-compose.yml:10-13`).
- `restart: unless-stopped` (`docker-compose.yml:20`). O healthcheck usa `/api/health` (`Dockerfile:56-57`).
- A imagem base é `python:3.12-slim` e o container roda **sem `USER`**, ou seja, como root (`Dockerfile:16-66`). O container encerra se o backend ou o frontend cair (`Dockerfile:60-66`).

---

## 7. Tudo que acessa a internet

| # | O que | Quando | Referência | Necessário em produção? |
| --- | --- | --- | --- | --- |
| 1 | `pnpm` via corepack e `pnpm install` (registro npm) | Build da imagem | `Dockerfile:5`, `:8` | Não (só build) |
| 2 | `apt-get` (Debian) e **`curl ... deb.nodesource.com/setup_22.x \| bash -`** | Build | `Dockerfile:19-31` | Não (só build) ⚠ script remoto executado como root |
| 3 | `pip install` (PyPI) | Build | `Dockerfile:37` | Não (só build) |
| 4 | **Download de pesos** dos *releases* do GitHub `kongesque/locus-vision` (`httpx`, `follow_redirects`) | Operação, quando um usuário aciona `POST /api/models/download` | `backend/model_catalog.json:9-11` etc., `backend/routers/models.py:179-199`, `backend/services/model_manager.py:340-376` | Só na instalação. Depois, pode-se copiar o `.onnx` para `data/models/` ou usar `POST /api/models/upload` (`backend/routers/models.py:208`) |
| 5 | Conversão `.pt` → ONNX com `ultralytics` (pode baixar recursos) | Operação, no upload de `.pt` | `backend/routers/models.py:16`, `:120-140` | Não. `ultralytics` **não está** em `backend/requirements.txt:1-15`, e a conversão falha com uma mensagem |
| 6 | WS-Discovery ONVIF (multicast UDP `239.255.255.250:3702`) | Operação, em `GET /api/cameras/discover` | `backend/services/discovery_service.py:134-141` | Só na rede local (não sai para a internet) |
| 7 | Fontes, CDN, telemetria, analytics de terceiros | – | Nenhuma ocorrência: busca por `https?://`, `cdn`, `googleapis`, `sentry`, `posthog` e `gtag` em `src/`, `static/` e `backend/` (fora dos testes e dos namespaces SOAP) | – |
| 8 | Fonte de vídeo arbitrária: `?source=` em `/api/cameras/snapshot` e `/api/cameras/preview` aceita qualquer URL ou caminho e a abre com OpenCV | Operação | `backend/routers/cameras.py:28-94` | ⚠ Pode ser usado para acessar URLs externas ou internas (SSRF) e arquivos locais. Detalhar na Etapa 2 |

Não há verificação automática de atualizações nem envio de telemetria. O `metrics_collector` só coleta dados locais (exposição em `backend/routers/metrics.py:19-40`).

---

## 8. Pontos de atenção para as Etapas 2 e 3 (só observações)

**Contagem e regras de negócio (Etapa 3)**
1. **O processamento é preguiçoso:** câmera sem navegador aberto não conta. Depois de um reinício, nada volta a contar até alguém abrir a tela (`backend/routers/livestream.py:63`, `:89`, `backend/main.py:40-57`). Isso conflita com o RNF de disponibilidade.
2. **O contador ao vivo não é cumulativo:** o GC de 10 s remove tracks de `zone_crossed_objects` (`backend/services/analytics_engine.py:141-157`). A ocupação precisa ser calculada a partir de `line_events` no DuckDB.
3. **Possível dupla contagem:** quando não há movimento, `process_frame` devolve o `last_result` anterior (`backend/services/analytics_engine.py:175-182`), e o laço volta a enfileirar os `line_events` desse resultado (`backend/services/livestream_manager.py:211-214`). Confirmar no Teste A da Etapa 5.
4. `direction` não filtra o evento, só alerta (`backend/services/analytics_engine.py:284-299`). O sentido "in" depende da ordem dos pontos desenhados (`backend/services/analytics_engine.py:58-66`).
5. O ByteTrack usa `frame_rate=30` fixo, mesmo quando a câmera roda a 24 ou 12 fps (`backend/services/analytics_engine.py:73-77`). Isso afeta o tempo de vida dos tracks.
6. Não há ocupação consolidada, zeramento diário, ajuste manual, auditoria, passagem de turno, PDF nem agrupamento de câmeras por entrada ou andar. A tabela `cameras` não tem esses campos (`backend/database.py:76-90`), e os relatórios ignoram `line_events` (`backend/routers/analytics.py:29-111`).
7. **YOLOX:** o catálogo só tem `yolox-s` no formato Hailo `.hef` (`backend/model_catalog.json:116-124`), sem ONNX para CPU. Além disso, o pós-processamento supõe a saída YOLOv8/11 `[1, 84, N]`, sem *objectness* (`backend/services/onnx_detector.py:160-211`), e a normalização 0–1 em RGB (`backend/services/onnx_detector.py:154-156`). Um YOLOX ONNX exigirá pós-processamento próprio. O modelo padrão hoje é `yolo11n` (Ultralytics, AGPL) (`backend/database.py:54`).

**Segurança e LGPD (Etapa 2)**
8. As URLs RTSP com credenciais ficam em texto puro no SQLite (`backend/database.py:80`) e são devolvidas pela API a qualquer usuário autenticado (`backend/models.py:188-201`, `backend/routers/cameras.py:154-163`).
9. Não há controle de papel fora de `settings`, e `/api/metrics` é público (`backend/main.py:90-98`).
10. O processamento em lote grava vídeo e foto em disco (seção 4.3). O MJPEG mostra a imagem ao vivo a qualquer autenticado, mas o PRD restringe isso ao administrador durante a configuração.
11. `object_tracks` e os arquivos Parquet guardam trajetórias sem prazo de descarte (`backend/services/archiver.py:61-83`).
12. Container como root, `/dev` montado inteiro, portas em `0.0.0.0` e `curl | bash` no build (`Dockerfile:16-66`, `docker-compose.yml:4-13`).
13. O CORS aceita qualquer IP privado, com `allow_credentials=True` (`backend/config.py:35-40`, `backend/main.py:78-85`). Não há HTTPS (cookies sem `secure` em HTTP, `src/hooks.server.ts:47`).
14. SSRF e leitura de arquivo local via `?source=` (`backend/routers/cameras.py:28-94`). SQL montado com f-string no archiver, mas com valores internos (`backend/services/archiver.py:63-83`).
15. O limite de login fica em memória e é por IP (`backend/routers/auth.py:32`). Ele se perde ao reiniciar e não cobre contas.
