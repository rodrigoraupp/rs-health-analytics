# Análise de Ocupação e Eficiência Hospitalar no Estado do Rio Grande do Sul

## Sobre o Projeto

Este projeto analisa os dados de ocupação hospitalar do estado do Rio Grande do Sul utilizando os dados públicos do **DATASUS**, mais especificamente o Sistema de Informações Hospitalares (**SIH-RD**). O período de análise compreende janeiro de 2024 a junho de 2026, o que totaliza aproximadamente 2 milhões de registros.

## Arquitetura e Desenvolvimento

O projeto adota os princípios da **Arquitetura em Medalhão** (Bronze, Silver e Gold) para garantir modularidade, reprodutibilidade e gestão eficiente de memória no processamento dos microdados de saúde pública. A **linhagem de dados** é definida da seguinte maneira:

### 1. Camada Bronze — Ingestão e Dados Brutos
- **Extração Automatizada:** Download e organização local de arquivos via script modular (`/src/ingestao.py`).
- **Fontes Integradas:**
  - Microdados de internações hospitalares do Rio Grande do Sul (Janeiro/2024 a Julho/2026) via [PySUS](https://pysus.readthedocs.io/en/latest/#).
  - Malha demográfica e códigos dos municípios via [API de Localidades do IBGE](https://servicodados.ibge.gov.br/api/docs/localidades#api-Municipios-municipiosGet) (`JSON`).
  - Metadados e dicionários legados de conversão (`.CNV`) extraídos do arquivo `TAB_SIH.zip` via FTP do DATASUS.

### 2. Camada Silver — Data Quality e Sanitização (`notebooks/01_data_quality.ipynb`)
- **Seleção das Variáveis de Interesse:** Escolha das colunas que correspondem aos objetivos do atual projeto.
- **Tratamento das Dimensões:** Os arquivos brutos adquiridos via FTP serão transformados com as devidas chaves primárias para comporem o Esquema em Estrela. Dimensões de sexo e codifcação da idade serão criadas manualmente.
- **Tipagem em Memória da Tabela Fato:** Sanitização das colunas através da criação de `VIEW` com remoção de espaços em branco ocultos (`TRIM`), tratamento de nulos (`NULLIF`) e conversão segura de valores decimais monetários, inteiros e datas (`TRY_CAST`).
- **Análise Exploratória e Checagem de Qualidade:** checagem de nulos e presença de códigos sentinela, análise de distribuições e de valores extremos.
- **Tratamento e Consolidação:** aplicar correções necessárias e gravar a tabela fato na camada silver.
<small><i>É a parte mais chata... Né?</i> 🧐</small>

### 3. Camada Gold — Análise Exploratória e Insights (`notebooks/02_eda.ipynb`)
- **Migração Hospitalar Estadual:** Mapeamento e ranqueamento temporal das Cidades Polo do Rio Grande do Sul com maior absorção de pacientes externos (2024–2026).
- **Divergência Volume vs. Custo:** Análise comparativa que isola o impacto do Ticket Médio por internação em municípios estratégicos como Pelotas e Caxias do Sul.
- **Matriz Origem-Destino (Pelotas):** Visualização da evolução do fluxo migratório regional direcionado ao polo hospitalar de Pelotas através de mapas de calor (*Heatmaps*) no Seaborn.

## Modelagem da Camada Silver

### 1. Esquema da Tabela Fato (`silver/fato/fato_sih_rs.parquet`)
Dos mais de 100 campos originais dos microdados do SIH-RD, foram selecionadas e tipadas 18 variáveis essenciais para a análise epidemiológica e financeira:

| Coluna Bruta (`raw_sih`) | Coluna Silver (`fato_sih`) | Tipo | Categoria / Papel |
| :--- | :--- | :--- | :--- |
| `DT_INTER` | `dt_internacao` | `DATE` | Data de internação do paciente |
| `DT_SAIDA` | `dt_saida` | `DATE` | Data de alta ou óbito (competência) |
| `MUNIC_RES` | `code_ibge_residencia` | `VARCHAR` | Chave IBGE (6 dígitos) do município de residência |
| `MUNIC_MOV` | `code_ibge_movimento` | `VARCHAR` | Chave IBGE (6 dígitos) do município do hospital |
| `DIAG_PRINC` | `cid_principal` | `VARCHAR` | Código CID-10 do diagnóstico principal |
| `ESPEC` | `cod_especialidade` | `USMALLINT` | Chave estrangeira -> `dim_especialidade` |
| `MARCA_UTI` | `marca_uti` | `UTINYINT` | Chave estrangeira -> `dim_marca_uti` |
| `RACA_COR` | `cod_raca_cor` | `UTINYINT` | Chave estrangeira -> `dim_raca_cor` |
| `NACIONAL` | `cod_nacionalidade` | `USMALLINT` | Chave estrangeira -> `dim_nacionalidade` |
| `COMPLEX` | `cod_complexidade` | `UTINYINT` | Nível de complexidade da internação |
| `IDENT` | `tipo_aih` | `UTINYINT` | Tipo da AIH (1 = Inicial, 5 = Continuidade) |
| `MORTE` | `ind_obito` | `UTINYINT` | Indicador de óbito hospitalar (0 = Não, 1 = Sim) |
| `SEXO` | `cod_sexo` | `UTINYINT` | Sexo (1 = Masculino, 3 = Feminino, 4 = Ignorado) |
| `COD_IDADE` | `cod_unidade_idade` | `UTINYINT` | Unidade da idade (2 = Dias, 3 = Meses, 4 = Anos, 5 = 100+) |
| `NASC` | `dt_nasc` | `DATE` | Data de nascimento
| `IDADE` | `idade` | `INTEGER` | Valor numérico da idade na unidade correspondente |
| `DIAS_PERM` | `dias_permanencia` | `INTEGER` | Total de dias de permanência hospitalar |
| `QT_DIARIAS` | `qt_diarias` | `INTEGER` | Quantidade de diárias pagas |
| `VAL_TOT` | `val_total_internacao` | `DECIMAL(15,2)` | Valor total pago pela AIH (R$) |

### 2. Mapeamento de Dicionários (`TAB_SIH.zip` -> `silver/dim/`)
Linhagem entre os arquivos auxiliares extraídos do pacote `TAB_SIH.zip` (DATASUS) e as tabelas dimensionais materializadas em Parquet na camada Silver:

| Arquivo `.CNV` (Bronze) | Coluna Bruta (`raw_sih`) | Chave Estrangeira (`fato_sih`) | Dimensão (`silver/dim/`) | Tipo da Chave | Descrição |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `NACION3D.CNV` | `NACIONAL` | `cod_nacionalidade` | `dim_nacionalidade.parquet` | `USMALLINT` | Nacionalidade do paciente |
| `LEITOS.CNV` | `ESPEC` | `cod_especialidade` | `dim_especialidade.parquet` | `USMALLINT` | Especialidade do leito hospitalar |
| `MARCAUTI.CNV` | `MARCA_UTI` | `marca_uti` | `dim_marca_uti.parquet` | `UTINYINT` | Tipo de leito de UTI utilizado |
| `RACACOR.CNV` | `RACA_COR` | `cod_raca_cor` | `dim_raca_cor.parquet` | `UTINYINT` | Raça/cor declarada do paciente |
| `IDENT.CNV` | `IDENT` | `tipo_aih` | `dim_tipo_aih` | `UTINYINT` | Tipo da AIH |
| `COMPLEX2.CNV` | `COMPLEX` | `cod_complexidade` | `dim_complex` | `UTINYINT` | Nível de complexidade da internação |


## Estrutura do Repo

O repositório está organizado da seguinte maneira:

```shell
.
├── docs
│   └── adr                           # architecture decision records
│       ├── 0001-fase-1-ingestao.md
│       └── 0002-arquitetura-medalhao-e-tipagem.md
├── notebooks
│   ├── 01_data_quality.ipynb         # silver
│   ├── 02_eda.ipynb                  # gold
│   └── 99_extraction.ipynb           # testes de conexão
├── src
│   ├── config.py
│   └── ingestao.py                   # bronze
├── environment.yml
├── README.md
└── setup.sh
```

Para montar uma árvore que mostra os diretórios e arquivos do repo, eu utilizei o pacote `tree`. Siga o passo a passo a seguir dentro do repositório para instalar e exibir a estrutura de diretórios em árvore.

```shell
# para instalar o pacote
sudo apt update && sudo apt install tree

# para exibir os arquivos respeitando o .gitignore
tree -I '.git' --gitignore --dirsfirst
```

## Como Reproduzir Este Projeto

Para garantir a reprodutibilidade, este projeto utiliza o gerenciador de ambientes Conda.

1. **Clone este repo**:

```shell
git clone https://github.com/rodrigoraupp/rs-health-analytics
cd rs-health-analytics
```

2. **Crie e ative o ambiente virtual**:

```shell
conda env create -f environment.yml
conda activate projeto_sih
```

3. **Autorize a execução do shell script e rode**:

```shell
chmod +x setup.sh
./setup.sh
```

## Como Citar Este Projeto

No formato ABNT:

> RAUPP, Rodrigo de Laforet Padilha. **Análise de Ocupação e Eficiência Hospitalar no Estado do Rio Grande do Sul**. Versão 1.0. Pelotas, 2026. Disponível em: <<https://github.com/rodrigoraupp/rs-health-analytics>>. Acesso em: 31 out. 2026.

No formato BibLaTeX:

```bibtex
@software{raupp2026rshealth,
  author       = {Raupp, Rodrigo de Laforet Padilha},
  title        = {Análise de Ocupação e Eficiência Hospitalar no Estado do Rio Grande do Sul},
  year         = {2026},
  version      = {1.0},
  url          = {[https://github.com/rodrigoraupp/rs-health-analytics](https://github.com/rodrigoraupp/rs-health-analytics)},
  urldate      = {2026-10-31},
  address      = {Pelotas}
}
```