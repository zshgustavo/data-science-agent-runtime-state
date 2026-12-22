# data-science-agent-runtime-state

Agente de ciência de dados com estado (*stateful*) construído com o **Google ADK (Agent Development Kit)** e implantado no **Agent Runtime** do Google Cloud, baseado no codelab oficial [Stateful Data Science Agent on Agent Runtime](https://codelabs.developers.google.com/next26/adk-deploy-scale).

> **Status do repositório:** repositório inicial contendo apenas este `README.md` e o arquivo [LICENSE](LICENSE). Os arquivos do agente (`data_science_agent/`) ainda serão adicionados seguindo as etapas abaixo.

## Visão geral

O objetivo deste projeto é construir um agente de ciência de dados que consulta conjuntos de dados reais no **BigQuery**, lembra as preferências do usuário entre sessões distintas e envia rastros de observabilidade para o **Google Cloud Trace**.

Este guia é destinado a desenvolvedores intermediários que já têm familiaridade com Python e Google Cloud.

### Principais recursos

- **BigQuery Toolset (`BigQueryToolset`):** explora esquemas e executa consultas SQL em conjuntos de dados públicos e privados do BigQuery — funciona tanto localmente quanto implantado.
- **Memory Bank (`PreloadMemoryTool` + `after_agent_callback`):** ativado automaticamente no Agent Runtime (via variável de ambiente `GOOGLE_CLOUD_AGENT_ENGINE_ID`), permitindo persistir e recuperar preferências e contexto entre sessões.
- **Observabilidade (Cloud Trace / OpenTelemetry):** registra etapas de raciocínio, chamadas de ferramentas, uso de tokens e latências por meio da API de Telemetria.

## Pré-requisitos

- Um projeto do **Google Cloud** com faturamento (*billing*) ativado.
- Um navegador web (como o Chrome).
- **Cloud Shell** (recomendado) ou, para execução local:
  - **Google Cloud SDK** (CLI `gcloud`)
  - **`uv`** (gerenciador de pacotes Python)
  - **Python 3.12+** (instalado automaticamente pelo `uv`, se necessário)

## Configuração do ambiente

### 1. Definir o projeto e ativar APIs

```bash
gcloud config set project <SEU_PROJECT_ID>

gcloud services enable \
  aiplatform.googleapis.com \
  bigquery.googleapis.com \
  telemetry.googleapis.com \
  --project=$(gcloud config get project)
```

| API | Finalidade |
| --- | --- |
| `aiplatform.googleapis.com` | Hospeda o agente no Agent Runtime, Sessions/Memory Bank e serve modelos Gemini |
| `bigquery.googleapis.com` | Execução de consultas SQL em conjuntos de dados do BigQuery |
| `telemetry.googleapis.com` | Coleta de rastros OpenTelemetry para observabilidade |

### 2. Instalar o ADK e dependências com `uv`

```bash
uv init --bare
uv add google-adk google-auth google-cloud-bigquery "google-cloud-aiplatform[agent_engines]"
```

O `uv` gerencia um ambiente virtual isolado automaticamente; execute comandos Python/ADK prefixando com `uv run`.

## Estrutura planejada do agente

```text
data-science-agent-runtime-state/
├── LICENSE
├── README.md
└── data_science_agent/        # criado nas etapas do codelab
    ├── .env                   # não versionar
    ├── __init__.py            # exporta `agent` para `adk web` / `adk eval`
    ├── agent.py               # LlmAgent + BigQueryToolset + Memory Bank + App
    └── requirements.txt       # dependências para o deploy no Agent Runtime
```

### Variáveis de ambiente (`data_science_agent/.env`)

```dotenv
GOOGLE_CLOUD_PROJECT=<SEU_PROJECT_ID>
GOOGLE_CLOUD_LOCATION=us-central1
GOOGLE_GENAI_USE_ENTERPRISE=True
OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true
```

> **Atenção:** `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true` registra o conteúdo completo de prompts e respostas no Cloud Logging. Útil para depuração, mas em produção defina como `false` (ou aplique políticas adequadas de tratamento de dados/PII). Não faça commit do arquivo `.env`.

### Dependências de deploy (`data_science_agent/requirements.txt`)

```text
google-adk
google-genai
google-auth
google-cloud-bigquery
python-dotenv
opentelemetry-instrumentation-google-genai
opentelemetry-instrumentation-httpx
opentelemetry-instrumentation-grpc
```

> **Importante:** não adicione `google-cloud-aiplatform` ao `requirements.txt` do agente. O comando `adk deploy` adiciona esse pacote automaticamente; declará-lo manualmente pode causar conflitos de versão do OpenTelemetry e impedir o envio de rastros para a aba **Traces**.

## Implantação no Agent Runtime

Execute a partir do diretório raiz do projeto (diretório pai de `data_science_agent/`):

```bash
uv run adk deploy agent_engine \
  --project=$(gcloud config get project) \
  --region=us-central1 \
  --display_name="Data Science Agent" \
  --otel_to_cloud \
  data_science_agent
```

O deploy costuma levar entre 5 e 10 minutos. As flags `--project` e `--region` têm precedência sobre os valores equivalentes definidos em `.env`, e `--otel_to_cloud` habilita a exportação de traces e logs OpenTelemetry para o Google Cloud.

## Permissões do BigQuery (IAM)

Após o deploy, o agente é executado com a conta de serviço gerenciada do Agent Runtime (`service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com`). Conceda acesso ao BigQuery:

```bash
PROJECT_NUMBER=$(gcloud projects describe $(gcloud config get project) \
  --format='value(projectNumber)')
SA="service-${PROJECT_NUMBER}@gcp-sa-aiplatform-re.iam.gserviceaccount.com"

# Necessário para executar consultas SQL no projeto de faturamento
gcloud projects add-iam-policy-binding $(gcloud config get project) \
  --member="serviceAccount:${SA}" \
  --role="roles/bigquery.jobUser"

# Necessário para ler metadados e dados de tabelas
gcloud projects add-iam-policy-binding $(gcloud config get project) \
  --member="serviceAccount:${SA}" \
  --role="roles/bigquery.dataViewer"
```

> Em produção, prefira conceder `roles/bigquery.dataViewer` no nível do conjunto de dados (*dataset*) em vez do projeto inteiro.

## Testes e observabilidade

1. No Google Cloud Console, abra **Deployments**, selecione o agente implantado e acesse a aba **Playground**.
2. Teste consultas no BigQuery, por exemplo:
   - *"List the tables in bigquery-public-data.hacker_news"*
   - *"Find the number of posts per year in bigquery-public-data.hacker_news.full"*
   - *"What was the year-over-year percentage change in posts?"*
3. Teste a persistência de memória:
   - Ensine uma preferência (ex.: *"Remember that my favorite dataset is bigquery-public-data.hacker_news"*), aguarde alguns segundos, clique em **New Session** e pergunte *"What is my favorite dataset?"*.
4. Inspecione a aba **Traces** para visualizar sessões, DAG de spans, chamadas de ferramentas e latências (os rastros podem levar 1–2 minutos para aparecer).

## Limpeza de recursos

Para evitar cobranças contínuas após concluir os testes:

- Exclua o agente implantado pela página **Deployments** no Google Cloud Console.
- Caso tenha criado um projeto exclusivo para o codelab, você também pode removê-lo com:

```bash
gcloud projects delete <SEU_PROJECT_ID>
```

## Referências

- [Codelab: Stateful Data Science Agent on Agent Runtime](https://codelabs.developers.google.com/next26/adk-deploy-scale)
- [Google ADK (`google-adk` no GitHub)](https://github.com/google/adk-python)
- [Documentação do `uv`](https://docs.astral.sh/uv/)

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.