### 1. Definição do Ambiente Relacional (Origem dos Dados)

**Responsável:** Guilherme Santana

- **Escolha do banco de dados relacional** (e.g., MySQL, PostgreSQL).
- **Configuração do banco de dados**.
- **Criação das tabelas**: Criar pelo menos 6 tabelas principais.
- **Geração de dados**: Utilizar a biblioteca Faker para gerar dados fictícios.

### 2. Ingestão de Dados

**Responsável:** Jean Carlos Nesi

- **Escolha da ferramenta de orquestração** (e.g., Apache Airflow, Prefect, Dagster).
- **Configuração da ferramenta de orquestração**.
- **Desenvolvimento dos scripts de ingestão**.
- **Teste da ingestão de dados**.

### 3. Criação do Data Lake

**Responsável:** Luigi Milanez

- **Configuração do object storage** (localmente com Docker ou na nuvem).
- **Definição das camadas do Data Lake** (Landing, Bronze, Silver, Gold).
- **Configuração inicial do Data Lake**.

### 4. Transformação dos Dados

**Responsável:** Bruna Savi

- **Desenvolvimento dos scripts de transformação** usando Apache Spark (Python/pyspark).
- **Movimentação dos dados entre as camadas** Bronze, Silver e Gold.
- **Teste e validação das transformações**.

### 5. Modelo Dimensional e KPIs

**Responsável:** Lucas Borba

- **Definição do modelo dimensional** (fatos e dimensões ou OBT).
- **Desenvolvimento do modelo dimensional na camada Gold**.
- **Definição dos 4 KPIs e 2 métricas**.

### 6. Dashboard

**Responsável:** Kauã Librelato

- **Escolha da ferramenta de visualização** (e.g., Power BI, Tableau).
- **Desenvolvimento do dashboard**.
- **Configuração para consumo dos dados da camada Gold**.
- **Teste e validação do dashboard**.

### 7. Publicação e Documentação

**Responsável:** Oziel Silveira

- **Configuração do repositório no GitHub**.
- **Documentação do trabalho usando MkDocs**.
- **Desenvolvimento do [README.md](http://readme.md/)**.
- **Gerenciamento de Pull Requests e issues no GitHub**.

### 8. Apresentação

**Responsáveis:** Todos

- **Preparação da apresentação em PowerPoint** ou similar.
- **Revisão do resumo teórico** e preparação dos slides.
- **Demonstração prática da jornada dos dados** até o dashboard.
- **Ensaios da apresentação**.

---