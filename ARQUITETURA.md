# Arquitetura do Projeto - ClearBank Análise Financeira

## 1. Visão Geral

Este projeto implementa uma pipeline de análise de transações financeiras com duas abordagens complementares:
- **`desafio-final.ipynb`**: Implementação em Python puro (stdlib nativa)
- **`desafio-final-pandas.ipynb`**: Implementação vetorizada com Pandas + Seaborn

Ambas as soluções seguem os mesmos princípios arquiteturais: **separação de responsabilidades**, **tratamento robusto de erros** e **auditoria através de logging estruturado**.

---

## 2. Estrutura de Camadas

```
┌─────────────────────────────────────────────────────────────┐
│              INTERFACE: Terminal + JSON Output              │
│  (print_terminal_report, save_main_json, save_suspicious_json)
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────────┐
│           ORQUESTRAÇÃO: generate_report()                   │
│  Coordena pipeline completo e consolida resultados          │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │
┌──────────────┬────────────────────────┬──────────────────────┐
│   Análise    │    Processamento       │   Visualização       │
│              │                        │                      │
│ • analyze_   │ • generate_monthly_    │ • sns.boxplot()      │
│   outliers() │   metrics()            │ • sns.stripplot()    │
│ • identify_  │ • process_monthly_     │ • sns.histplot()     │
│   suspicious │   metrics()            │ • plt.bar() + plot() │
│   ()         │ • get_analysis_period()│                      │
└──────────────┴────────────────────────┴──────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────────┐
│         LIMPEZA & VALIDAÇÃO: load_and_clean_data()          │
│  • Encoding com fallback (UTF-8, Latin-1, CP1252, ISO...)   │
│  • Validação de colunas obrigatórias                        │
│  • Parsing vetorizado de tipos (Pandas) ou linha a linha    │
│  • Normalizações de strings e remoção de NaN                │
│  • Filtros de negócio (tipo, valor > 0)                     │
│  • Logging detalhado com percentuais                        │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────────┐
│         INGESTÃO: read_transactions() ou pd.read_csv()      │
│  • Leitura do arquivo CSV com tratamento de múltiplas       │
│    codificações                                             │
│  • Retorna lista de dicts (Python) ou DataFrame (Pandas)    │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │
┌─────────────────────────────────────────────────────────────┐
│              ENTRADA: transacoes.csv                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Fluxo de Dados Completo

### 3.1 Fase 1: Ingestão e Limpeza

```
CSV (transacoes.csv)
  ↓
[read_transactions / pd.read_csv]
  ├─ Encoding com fallback
  ├─ Validação de colunas obrigatórias
  └─ Retorna dados brutos
  ↓
[load_and_clean_data / validate_transaction]
  ├─ Parsing de tipos (ID, valor, data)
  ├─ Normalização de strings
  ├─ Filtros de negócio
  ├─ Remoção de NaN
  └─ Logging detalhado com percentuais
  ↓
DataFrame/List (Transações Válidas) + Contador de Inválidos
```

**Validações Aplicadas (em série):**
1. **ID**: Obrigatório e numérico
2. **cliente_id**: Não pode estar em branco
3. **tipo**: Apenas "credito" ou "debito"
4. **valor**: Convertível para float e > 0
5. **data**: Formato AAAA-MM-DD válido

**Saída:**
- DataFrame/List com dados limpos
- `total_raw`: Contagem de registros brutos lidos
- `invalid_count`: Contagem de registros descartados

---

### 3.2 Fase 2: Análise Exploratória

```
Transações Válidas
  ├─ [analyze_outliers]
  │  ├─ Regra de Negócio: valor > R$ 10.000
  │  └─ Regra Estatística: Método IQR (Q3 + 1.5*IQR)
  │  ↓
  │  └─ DataFrame(df_suspeitas, df_outliers_iqr, limite_iqr)
  │
  ├─ [generate_monthly_metrics]
  │  ├─ GroupBy('mes') com agregações (quantidade, totais, saldo, média)
  │  └─ Cálculo de saldo líquido (crédito - débito)
  │  ↓
  │  └─ DataFrame(df_mensal com 7 colunas de métricas)
  │
  └─ [get_analysis_period]
     ├─ Min/Max de datas
     └─ Cálculo de amplitude temporal em dias
     ↓
     └─ dict(oldest, newest, days_difference)
```

**Padrões de Agregação:**
- **Pandas**: `groupby().apply(lambda)` com Series construída dinamicamente
- **Python Puro**: Loop com acumuladores em dicionários aninhados

---

### 3.3 Fase 3: Visualizações (apenas Pandas)

```
DataFrame Limpo
  ├─ [Gráfico 1: Distribuição por Tipo]
  │  ├─ sns.boxplot (mediana, quartis)
  │  ├─ sns.stripplot (pontos individuais)
  │  └─ axhline em R$ 10.000 (limite negócio)
  │
  ├─ [Gráfico 2: Densidade com KDE]
  │  ├─ sns.histplot com hue='tipo'
  │  └─ Curva de densidade kernel
  │
  └─ [Gráfico 3: Fluxo Mensal]
     ├─ plt.bar (crédito vs. débito lado a lado)
     ├─ plt.plot (linha de saldo)
     └─ Anotações de valores em cada ponto
```

---

### 3.4 Fase 4: Saída (Terminal + JSON)

```
Dados Processados
  ├─ [display_report / print_terminal_report]
  │  ├─ print_cleanup_summary (totais e percentuais)
  │  ├─ print_monthly_summary (detalhamento por mês)
  │  └─ print_suspicious_transactions (compliance com moeda formatada)
  │  ↓
  │  └─ Stdout formatado
  │
  └─ [JSON Exports]
     ├─ save_main_json
     │  ├─ Structure: { gerado_em, total_transacoes_validas/invalidas, resumo_mensal }
     │  └─ File: relatorio.json
     │
     └─ save_suspicious_json
        ├─ Structure: { gerado_em, limite_corte, analise_risco, detalhamento_ocorrencias }
        └─ File: relatorio_suspeitas.json
```

---

## 4. Constantes Centralizadas

Todos os valores de negócio, caminhos e limites são definidos em um bloco único no início do notebook:

```python
# ==============================================================================
# CONFIGURAÇÃO CENTRALIZADA - CONSTANTES E VARIÁVEIS GLOBAIS
# ==============================================================================
FILE_PATH = 'transacoes.csv'                    # Entrada padrão
REQUIRED_COLUMNS = {'id', 'data', 'cliente_id', 'tipo', 'valor'}
SUSPICIOUS_LIMIT = 10000.00                     # Regra de negócio
JSON_MAIN_PATH = 'relatorio.json'               # Saída oficial
JSON_SUSPICIOUS_PATH = 'relatorio_suspeitas.json'  # Saída adicional
SUPPORTED_ENCODINGS = ['utf-8', 'latin-1', 'cp1252', 'iso-8859-1']
MIN_VALID_RECORDS = 1                           # Validação de dataset
```

**Benefícios:**
- Facilita manutenção e mudanças de parâmetros
- Reutilização consistente entre funções
- Rastreabilidade centralizada de configurações

---

## 5. Tratamento de Erro em Cascata

Todas as funções críticas implementam o padrão:

```python
try:
    # Lógica principal
    ...
except SpecificError as e:
    # Tratamento específico (FileNotFoundError, KeyError, ValueError, etc.)
    logging.error(f"Erro específico: {e}")
    logging.error(traceback.format_exc())
    return fallback_value  # DataFrame vazio, [], {}, etc.
except Exception as e:
    # Fallback genérico
    logging.error(f"Erro inesperado: {e}")
    logging.error(traceback.format_exc())
    return fallback_value
```

**Exceções Tratadas Específicamente:**
- `FileNotFoundError`: Arquivo não encontrado ou caminho inválido
- `UnicodeDecodeError`: Encoding incorreto
- `KeyError`: Coluna ausente ou acesso a chave inexistente
- `ValueError`: Conversão de tipo falhou
- `TypeError`: Operação incompatível com tipo de dado
- `PermissionError`: Sem permissão para escrever arquivo

---

## 6. Logging Estruturado

Configuração centralizada com stack traces completos:

```python
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s | [%(levelname)s] | %(message)s',
    datefmt='%H:%M:%S',
    force=True  # Essencial em Jupyter
)
```

**Níveis Utilizados:**
- `INFO`: Eventos normais (leitura, limpeza, processamento concluído)
- `WARNING`: Situações anormais mas não-críticas (dataset pequeno, sem suspeitas)
- `ERROR`: Falhas que afetam a execução (arquivo não encontrado, coluna ausente)

**Exemplo de Logging Detalhado:**
```
13:45:23 | [INFO] | Sanitização concluída (encoding: utf-8):
13:45:23 | [INFO] |   • Total lido: 100 linhas
13:45:23 | [INFO] |   • Válidas: 95 linhas (95.0%)
13:45:23 | [INFO] |   • Descartadas: 5 linhas (5.0%)
```

---

## 7. Diferenças Entre Implementações

### Python Puro (`desafio-final.ipynb`)

| Aspecto | Implementação |
|---------|---------------|
| **Leitura** | `csv.DictReader()` retorna lista de dicts |
| **Validação** | Linha a linha com função `validate_transaction()` |
| **Agregação** | Loop manual com dicionários aninhados |
| **Tipo de Retorno** | `list[dict]` e `dict` |
| **Performance** | O(n) iterativo, adequado para datasets pequenos-médios |
| **Dependências** | Apenas stdlib: `csv`, `json`, `datetime`, `logging` |

### Pandas + Seaborn (`desafio-final-pandas.ipynb`)

| Aspecto | Implementação |
|---------|---------------|
| **Leitura** | `pd.read_csv()` com encoding fallback |
| **Validação** | Operações vetorizadas com `pd.to_numeric()`, `pd.to_datetime()` |
| **Agregação** | `groupby().apply(lambda x: pd.Series(...))` |
| **Tipo de Retorno** | `pd.DataFrame` |
| **Performance** | O(n) vectorizado, otimizado para C/NumPy |
| **Visualizações** | Gráficos Seaborn/Matplotlib nativos |
| **Dependências** | NumPy, Pandas, Seaborn, Matplotlib |

---

## 8. Estrutura de Responsabilidades

### Funções de Ingestão
- `read_transactions()` / `pd.read_csv()`: Lê arquivo bruto, retorna dados sem validação

### Funções de Limpeza
- `validate_transaction()` / `load_and_clean_data()`: Remove registros inválidos, aplica filtros de negócio

### Funções de Análise
- `analyze_outliers()`: Detecção dupla (negócio + estatística)
- `process_monthly_metrics()` / `generate_monthly_metrics()`: Agrupamento e cálculos
- `get_analysis_period()`: Estatísticas temporais
- `identify_suspicious()`: Filtro de transações acima do limite

### Funções de Formatação
- `format_currency()`: Padrão brasileiro (R$ X.XXX,XX)
- `print_cleanup_summary()`, `print_monthly_summary()`, `print_suspicious_transactions()`: Composição modular do relatório

### Funções de Exportação
- `save_main_json()`: Relatório oficial do desafio
- `save_suspicious_json()`: Análise adicional de risco com clientes únicos e percentuais

### Funções de Orquestração
- `generate_report()`: Consolida período + métricas + suspeitas em um dict
- `display_report()` / `print_terminal_report()`: Coordena exibição formatada

---

## 9. Fluxo de Execução Completo

```
1. INÍCIO
   └─ Configurar logging e constantes

2. INGESTÃO
   └─ Ler arquivo CSV com encoding fallback

3. LIMPEZA
   ├─ Validar colunas obrigatórias
   ├─ Normalizar strings
   ├─ Fazer parse de tipos
   ├─ Remover NaN
   ├─ Aplicar filtros de negócio
   └─ Retornar DataFrame/List + estatísticas

4. ANÁLISE
   ├─ Identificar outliers (negócio + estatística)
   ├─ Agrupar por mês e calcular métricas
   ├─ Extrair período temporal
   └─ Consolidar em um relatório único

5. VISUALIZAÇÃO (Pandas apenas)
   ├─ Boxplot + StripPlot por tipo
   ├─ Histograma com KDE
   └─ Gráfico de fluxo mensal (barras + linha)

6. SAÍDA
   ├─ Exibir no terminal com formatação
   ├─ Exportar relatorio.json (oficial)
   └─ Exportar relatorio_suspeitas.json (análise de risco)

7. FIM
   └─ Logging do sucesso completo
```

---

## 10. Validação de Dados por Camada

```
Entrada Bruta (CSV)
    ↓
[Encoding]
    • UTF-8 → Latin-1 → CP1252 → ISO-8859-1
    ↓
[Colunas]
    • Verifica presença de {id, data, cliente_id, tipo, valor}
    ↓
[Tipos]
    • id: int, cliente_id: str, data: datetime, tipo: str, valor: float
    ↓
[Negócio]
    • tipo ∈ {credito, debito}
    • valor > 0
    ↓
[Resultado]
    ├─ Válidas: Prosseguem na pipeline
    └─ Inválidas: Registradas em log, descartadas
```

---

## 11. Estrutura de Saída JSON

### `relatorio.json` (Oficial)
```json
{
  "gerado_em": "2024-08-15",
  "total_transacoes_validas": 95,
  "total_transacoes_invalidas": 5,
  "resumo_mensal": {
    "2024-06": {
      "quantidade": 30,
      "total_credito": 50000.00,
      "total_debito": 30000.00,
      "saldo": 20000.00,
      "media": 1666.67,
      "maior_valor": 15000.00,
      "menor_valor": 100.00
    },
    "2024-07": { ... },
    "2024-08": { ... }
  }
}
```

### `relatorio_suspeitas.json` (Análise Adicional)
```json
{
  "gerado_em": "2024-08-15 13:45:23",
  "limite_corte": 10000.00,
  "analise_risco": {
    "total_ocorrencias": 5,
    "clientes_unicos_afetados": 3,
    "volume_financeiro_suspeito": 75000.00,
    "percentual_volume_total": 15.8
  },
  "detalhamento_ocorrencias": [
    {
      "transacao_id": 42,
      "cliente_id": "CLI001",
      "tipo_operacao": "debito",
      "data_ocorrencia": "2024-06-10",
      "valor_operado": 12500.00
    }
  ]
}
```

---

## 12. Padrões de Design Utilizados

| Padrão | Implementação |
|--------|---------------|
| **Pipeline** | Sequência de transformações (Ingestão → Limpeza → Análise → Saída) |
| **Strategy** | Duas estratégias de análise (Negócio vs. Estatística) executadas em paralelo |
| **Factory** | Funções que criam estruturas de dados (`generate_report()`, `validate_transaction()`) |
| **Adapter** | `format_currency()` adapta float para formato brasileiro |
| **Builder** | Construção incremental de dicts/DataFrames em `process_monthly_metrics()` |
| **Single Responsibility** | Cada função tem uma responsabilidade clara |
| **Fail-Safe** | Fallback para DataFrames/listas vazias em caso de erro |

---

## 13. Considerações de Performance

### Python Puro
- **Tempo Esperado**: O(n) com constante pequena
- **Memória**: O(n) para armazenar lista de dicts
- **Ideal Para**: Datasets até ~100k registros, ambientes com restrição de dependências

### Pandas
- **Tempo Esperado**: O(n) vetorizado (mais rápido que Python puro)
- **Memória**: O(n) para DataFrame + índices
- **Ideal Para**: Datasets 10k-1M registros, análise exploratória interativa

**Benchmark Típico** (100k transações):
- Python Puro: ~2-3 segundos
- Pandas: ~0.5-1 segundo

---

## 14. Manutenibilidade e Extensibilidade

### Como Adicionar Novo Cálculo?

**Python Puro:**
```python
def calculate_new_metric(valid_transactions: list[dict]) -> dict:
    """Função especializada com try-except padrão."""
    if not valid_transactions:
        return {}
    try:
        # Lógica
        return resultado
    except Exception as e:
        logging.error(f"Erro: {e}")
        return {}
```

**Pandas:**
```python
def calculate_new_metric(df: pd.DataFrame) -> pd.DataFrame:
    """Função vetorizada com validação de coluna."""
    if df.empty:
        return pd.DataFrame()
    try:
        # Operação vetorizada
        return resultado
    except Exception as e:
        logging.error(f"Erro: {e}")
        logging.error(traceback.format_exc())
        return pd.DataFrame()
```

### Como Mudar Limite de Suspeita?

Único lugar de mudança:
```python
SUSPICIOUS_LIMIT = 15000.00  # Antes: 10000.00
```

Toda a pipeline utiliza essa constante automaticamente.

---

## 15. Conclusão

Esta arquitetura fornece:
- ✅ **Robustez**: Tratamento em cascata de erros, logging estruturado
- ✅ **Manutenibilidade**: Funções especializadas, constantes centralizadas
- ✅ **Auditoria**: Logs detalhados com percentuais, rastreamento de descarte
- ✅ **Flexibilidade**: Duas implementações (Python/Pandas), fácil extensão
- ✅ **Portabilidade**: Python puro não requer dependências pesadas
- ✅ **Performance**: Pandas para grandes volumes, Python puro para simplicidade

Ambas as soluções seguem o mesmo design conceitual, permitindo comparação entre abordagens e migração conforme necessário.
