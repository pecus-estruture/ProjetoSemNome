# PECUS Consultoria em Licitações

Aplicação Node.js + Express para pesquisar resultados públicos do PNCP, identificar fornecedores não vencedores e gerar uma visão de prospecção comercial.

## Executar localmente

```bash
npm install
cp .env.example .env
npm start
```

Abra `http://localhost:3000`.

## Variáveis de ambiente

- `PNCP_API_BASE_URL` (ou `PNCP_API_URL`): base da API de consulta do PNCP. O padrão é `https://pncp.gov.br/api/consulta`. A busca usa `GET /v1/contratacoes/atualizacao`, `codigoModalidadeContratacao=6` (Pregão Eletrônico) e `pagina=1`.
- `PNCP_DATA_API_BASE_URL` (ou `PNCP_API_DATA_BASE_URL`): base para itens, resultados e histórico. O padrão é derivado como `https://pncp.gov.br/api/pncp/v1`.
- `NVIDIA_API_KEY`: chave NVIDIA para resumir cada ocorrência em uma frase. `NVIDIA_API_URL` (ou `NVIDIA_API_BASE_URL`) e `NVIDIA_MODEL` são opcionais.
- `GOOGLE_SHEETS_WEBHOOK_URL` (ou `GOOGLE_SHEETS_URL`): endpoint que recebe `POST` com `{ action, filtros, leads }` e responde a `GET` com os leads salvos. Sem a variável, a aplicação continua funcionando apenas em memória.
- `TELEGRAM_API_BASE_URL` (ou `TELEGRAM_API_URL`), `TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID`: envio do resumo da pesquisa para o Telegram.
- `PORT`: porta HTTP, definida automaticamente pelo Render quando disponível.
- `MAX_LEADS`, `PNCP_MAX_CONTRATACOES` e `PNCP_MAX_DETAIL_CONTRATACOES`: limites operacionais opcionais. O padrão geral é de até 300 contratações listadas e 60 detalhadas; para escopo federal, os limites são reduzidos para 100 listadas e 20 detalhadas por pesquisa, evitando que um lote federal bloqueie o serviço no Render. `PNCP_FEDERAL_MAX_CONTRATACOES` e `PNCP_FEDERAL_MAX_DETAIL_CONTRATACOES` ajustam esses limites.
- `PNCP_MAX_IN_FLIGHT`: número máximo de chamadas PNCP simultâneas; padrão 2. `PNCP_CACHE_TTL_MS`: tempo de cache em memória para itens, resultados, histórico e resumos; padrão 10 minutos.
- `MAX_SEARCH_DAYS`: limite do período informado pelo usuário; padrão de 730 dias (2 anos). O backend divide automaticamente o período em janelas de até 31 dias para consultar o PNCP.
- Os logs do Render usam o prefixo `[NVIDIA]` para indicar se o resumo foi iniciado, concluído, retornou sem conteúdo ou caiu no resumo local de fallback. O `/api/health` também informa se `NVIDIA_API_KEY` está configurada.
- `PNCP_UPDATE_MAX_PAGES`: limite máximo de páginas consultadas por janela na API de atualização. `PNCP_MAX_SEARCH_PAGES` e `PNCP_FEDERAL_MAX_SEARCH_PAGES` aplicam tetos de páginas para as fontes de contratação e têm padrão 2. `PNCP_PAGE_SIZE` usa 50 registros por página em estado/cidade; `PNCP_FEDERAL_PAGE_SIZE` usa 10 no escopo federal, pois o PNCP costuma exceder o timeout ao montar páginas federais grandes.
- `PNCP_FEDERAL_PORTAL_SEARCH`: no escopo federal, usa primeiro a busca pública do portal (`/api/search/`) com `esferas=F`, ano, modalidade e status, evitando que o primeiro lote nacional seja composto apenas por municípios/estados. O backend filtra novamente a data de publicação e confirma itens/resultados nas rotas oficiais. `PNCP_FEDERAL_PORTAL_MAX_PAGES`/`PNCP_FEDERAL_PORTAL_MAX_ITEMS` têm padrão 60/1800; `PNCP_PORTAL_PAGE_SIZE` usa 30 e `PNCP_PORTAL_SEARCH_TIMEOUT_MS` usa 15000 ms.
- `PNCP_REQUEST_TIMEOUT_MS`: timeout de cada chamada ao PNCP. `PNCP_SOURCE_ATTEMPTS` controla as tentativas por página, padrão 2; o backoff é aplicado apenas a falhas transitórias e respeita `Retry-After` quando o PNCP responde 429.
- `PNCP_PUBLICATION_FALLBACK`: mantém ativa a consulta complementar à rota `/v1/contratacoes/publicacao` quando a rota de atualização estiver instável; padrão `true`.
- `PNCP_FALLBACK_ON_TIMEOUT`: permite tentar a outra fonte depois de timeout/falha de rede; padrão `true`. Para o escopo federal, o fallback permanece ativo mesmo se essa variável estiver antiga como `false`, evitando que um timeout da publicação encerre a pesquisa sem dados.
- `PNCP_UPDATE_FALLBACK_TIMEOUT_MS`: tempo para aguardar a rota de atualização antes de usar a publicação como fallback; padrão 15000 ms.
- `PNCP_PUBLICATION_TIMEOUT_MS`: timeout da consulta de publicação usada como fallback; padrão 30000 ms.
- `PNCP_DATA_REQUEST_TIMEOUT_MS`: timeout das consultas de itens, resultados e histórico; padrão 20000 ms.
- `PNCP_MIN_INTERVAL_MS`: intervalo mínimo entre o início de chamadas ao PNCP; padrão 250 ms.
- `PNCP_RATE_LIMIT_COOLDOWN_MS`: pausa aplicada depois de uma resposta HTTP 429 do PNCP; padrão 10000 ms.
- `PNCP_PRIMARY_SOURCE`: fonte consultada primeiro; padrão `publicacao`, mais adequada para pesquisas históricas. Use `atualizacao` somente se precisar priorizar alterações recentes.
- `PNCP_RETRY_429`: repete uma vez as respostas 429 respeitando o intervalo informado pelo servidor; padrão `true`. `PNCP_HTTP_REFERER` e `PNCP_HTTP_USER_AGENT` definem os cabeçalhos de navegador enviados às APIs do PNCP para reduzir bloqueios do WAF.
- `PNCP_DOCUMENTS_ENABLED`: habilita a leitura dos anexos oficiais quando o resultado estruturado não identifica fornecedores não vencedores. O serviço prioriza atas de sessão/contratação e resultados, ignora minutas e documentos preparatórios, extrai participantes de tabelas `Participantes e Propostas`, exclui o vencedor por item e registra a linha original como evidência; a NVIDIA complementa a leitura de ocorrências. `PNCP_DOCUMENTS_MAX_PER_SEARCH` (120), `PNCP_DOCUMENTS_MAX_PER_CONTRACT` (2), `PNCP_DOCUMENT_MAX_DOWNLOAD_BYTES` (20 MB), `PNCP_DOCUMENT_MAX_FILE_BYTES` (30 MB), `PNCP_DOCUMENT_MAX_PAGES` (100), `PNCP_DOCUMENT_MAX_TEXT_CHARS` (160 mil) e `PNCP_DOCUMENT_MAX_EXCERPTS` (10) limitam o trabalho por pesquisa/anexo.
- `PNCP_MAX_FAILED_WINDOWS`: número de janelas consecutivas que podem falhar antes de interromper uma pesquisa extensa; padrão 1. Resultados já obtidos são preservados.
- `MAX_ACTIVE_SEARCHES`: quantidade de pesquisas simultâneas permitidas no serviço; padrão 1, evitando que várias consultas concorrentes provoquem limite de requisições no PNCP.
- `NVIDIA_CONCURRENCY`: quantidade de resumos NVIDIA simultâneos; padrão 2. `NVIDIA_REASONING_BUDGET=0` desativa o orçamento de raciocínio do Nemotron para priorizar a frase final; o backend também aceita respostas compatíveis que usem `message.content`, `choices[].text` ou `message.reasoning_content`. `SEARCH_JOB_TTL_MS`: tempo de retenção dos resultados das pesquisas assíncronas; padrão 1 hora.
- `IBGE_API_BASE_URL`: base usada pelo backend para carregar municípios conforme a UF selecionada; padrão `https://servicodados.ibge.gov.br/api/v1/localidades/estados`.

A camada de transporte aplica padrões de tolerância observados nos clientes públicos [AnxietyLab/pncp-cli](https://github.com/AnxietyLab/pncp-cli) e [LicitaFlow](https://github.com/Enzo47961/licitaflow-licitacoes): headers compatíveis com o portal, detecção de página HTML do WAF, backoff para falhas transitórias, cache/deduplicação já existente no SaaS e páginas menores quando o escopo federal é consultado. O código do SaaS continua em Node.js e consulta somente as APIs públicas oficiais do PNCP.

Pesquisas assíncronas mostram no painel a etapa atual, estendem a espera para consultas longas e retornam diagnóstico dos contratos, itens, resultados, anexos lidos, páginas analisadas, não vencedores e falhas de detalhamento. Leads extraídos de documentos guardam o trecho de evidência e um link direto à página do anexo no PNCP. PDF digitalizado sem camada de texto é sinalizado; esta versão não faz OCR.

O webhook da planilha deve aceitar o lote enviado pela aplicação. Cada lead contém fornecedor, identificação, objeto, classificação, ocorrência, resumo da IA, órgão, data e link do PNCP. A implementação do webhook pode fazer `upsert` usando o campo `id`.

## Escopos da pesquisa

`POST /api/buscar` aceita `escopo` como `estado`, `cidade` ou `federal`. O escopo estadual usa a UF da unidade compradora e filtra órgãos estaduais pelo código oficial `orgaoEntidade.esferaId=E`; o municipal usa UF e código IBGE da unidade; o federal consulta sem UF e filtra `orgaoEntidade.esferaId=F`. A busca prioriza a rota oficial de publicação e usa a rota de atualização como fallback, evitando que uma indisponibilidade do índice de atualização elimine os leads. Os resultados e o status dos itens são confirmados nas rotas oficiais de itens e resultados da contratação.

O dashboard usa `POST /api/buscar/async` e consulta `GET /api/buscar/status/:jobId`, evitando manter a requisição do navegador aberta durante a consulta ao PNCP. A rota síncrona `POST /api/buscar` continua disponível para integrações existentes.

A tela também oferece palavra-chave, status, tipo de instrumento convocatório, ano, modalidade, órgão, unidade, UF, município, esfera, poder, fonte/plataforma, emenda parlamentar, normativos, amparos legais, modo de disputa, critério de julgamento, fornecedor/arrematante, item sigiloso e nota fiscal eletrônica. A rota `GET /api/municipios?uf=GO` carrega a lista de municípios do estado escolhido via IBGE.

## Deploy no Render

Crie um Web Service apontando para este repositório, com:

- Build command: `npm install`
- Start command: `npm start`

Configure as variáveis do `.env.example` no painel do Render. O código não depende de arquivo `.env` no Render: todas as chamadas externas usam `process.env` e o serviço escuta a porta fornecida por `process.env.PORT`. Depois, crie o secret `RENDER_URL` no GitHub Actions com a URL pública do serviço, por exemplo `https://sua-aplicacao.onrender.com`.

## Workflow diário

`.github/workflows/cron-diario.yml` roda às 10:00 UTC (07:00 em Brasília), envia `escopo=estado`, `UF=GO` e pesquisa o dia anterior pela rota protegida `/api/cron/buscar`. Se `CRON_SECRET` estiver definido no GitHub e no Render, o workflow envia o header `Authorization: Bearer ...`; a rota pública `/api/buscar` continua disponível para o dashboard.




