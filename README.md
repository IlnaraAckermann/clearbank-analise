# Análise Financeira com Python 📊

> **Projeto Final** - Pós-Graduação em IA e Automação | [Rocketseat](https://www.rocketseat.com.br/)

## 📋 Sobre o Projeto

Pipeline de **análise e validação de transações financeiras** desenvolvido como desafio final da Pós-Graduação em IA e Automação da Rocketseat. O projeto processa um arquivo CSV com transações bancárias, aplicando validação rigorosa, geração de métricas mensais, identificação de anomalias e exportação de relatórios estruturados em JSON.

---

## 🎯 Funcionalidades Implementadas

### ✅ Solução Principal (desafio-final.ipynb)

**Módulos Nativos de Python** - Sem dependências externas além de stdlib:

- ✓ Leitura CSV com `csv.DictReader()`
- ✓ Validação rigorosa com `try/except` em 3+ situações
- ✓ Organização em 5+ funções com responsabilidades separadas
- ✓ Manipulação de datas com `datetime` e extração de períodos
- ✓ Agrupamento mensal com cálculo de 7 métricas financeiras
- ✓ Detecção de transações suspeitas (limite: R$ 10.000,00)
- ✓ Exportação em JSON estruturado
- ✓ Relatório formatado no terminal com padrão monetário brasileiro

### ✅ Análise Avançada (desafio-final-pandas.ipynb)

**Stack Profissional** - Pandas, Seaborn, Matplotlib:

- ✓ Ingestão e limpeza vetorizada com Pandas
- ✓ Análise de outliers: Regra de Negócio vs. Método IQR (Intervalo Interquartil)
- ✓ Visualizações exploratórias (Boxplot, Histogram com KDE, Saldo Mensal)
- ✓ Comparativo de resultados entre solução nativa e Pandas (valores idênticos)
- ✓ Relatórios e gráficos prontos para apresentação

---

## 📂 Estrutura de Arquivos

```
clearbank-analise/
├── desafio-final.ipynb              # ✨ Solução principal (módulos nativos)
├── desafio-final-pandas.ipynb       # 🐼 Solução com Pandas (opcional)
├── transacoes.csv                   # 📋 Dados brutos de entrada
├── relatorio.json                   # 📊 Saída: métricas agregadas
├── relatorio_suspeitas.json         # ⚠️ Saída: transações suspeitas
├── grafico.png                      # 📈 Visualizações (Saldo Mensal)
├── grafico_bloxplot-histogram.png   # 📊 Visualizações (Boxplot + Histogram)
└── README.md                        # 📄 Este arquivo
```

---

## 🚀 Como Executar

### Opção 1: Google Colab (Recomendado)

1. Abra o notebook `desafio-final.ipynb` no [Google Colab](https://colab.research.google.com)
2. Faça upload do arquivo `transacoes.csv`
3. Execute todas as células em ordem (Ctrl+Shift+Enter no Colab)
4. Os arquivos de saída serão gerados e podem ser baixados

### Opção 2: Jupyter Notebook Local

```bash
# 1. Instale as dependências
pip install pandas seaborn matplotlib numpy

# 2. Inicie o Jupyter
jupyter notebook

# 3. Abra o notebook desejado:
#    - desafio-final.ipynb (modo nativo)
#    - desafio-final-pandas.ipynb (com pandas)

# 4. Execute todas as células em ordem
```

### Opção 3: Python com IPython

```bash
# Execute o notebook via CLI
jupyter nbconvert --to notebook --execute desafio-final.ipynb
```

---

## 📤 Saídas Geradas

### 1. **relatorio.json**
Contém métricas agregadas por mês:
```json
{
  "gerado_em": "2026-08-15",
  "total_transacoes_validas": 15,
  "total_transacoes_invalidas": 6,
  "resumo_mensal": {
    "2026-01": {
      "quantidade": 4,
      "total_credito": 3750.0,
      "total_debito": 226.4,
      "saldo": 3523.6,
      "media": 994.1,
      "maior_valor": 3500.0,
      "menor_valor": 45.9
    }
  }
}
```

### 2. **relatorio_suspeitas.json**
Lista todas as transações acima de R$ 10.000,00:
```json
{
  "gerado_em": "2026-08-15",
  "limite_suspeita": 10000.0,
  "total_suspeitas": 1,
  "transacoes_suspeitas": [
    {
      "id": 8,
      "cliente_id": "CLI003",
      "data": "2026-02-14",
      "valor": 15000.0,
      "descricao": "Transferencia suspeita 1",
      "categoria": "transferencia"
    }
  ]
}
```

### 3. **Saída no Terminal**
Relatório formatado com separadores visuais:
```
═════════════════════════════════════════════════════════════════
                    RELATÓRIO FINANCEIRO - CLEARBANK
═════════════════════════════════════════════════════════════════

📊 RESUMO DA LIMPEZA DE DADOS
─────────────────────────────────────────────────────────────────
✓ Transações válidas: 15
✗ Transações inválidas: 6
📅 Período analisado: 2026-01-05 → 2026-03-15 (70 dias)

📈 MÉTRICAS MENSAIS
─────────────────────────────────────────────────────────────────
Mês: 2026-01
  • Quantidade de transações: 4
  • Total de créditos: R$ 3.750,00
  • Total de débitos: R$ 226,40
  • Saldo do mês: R$ 3.523,60
  • Valor médio por transação: R$ 994,10
  • Maior valor: R$ 3.500,00
  • Menor valor: R$ 45,90

⚠️ TRANSAÇÕES SUSPEITAS (> R$ 10.000,00)
─────────────────────────────────────────────────────────────────
ID: 8 | Cliente: CLI003 | Data: 2026-02-14 | Valor: R$ 15.000,00

═════════════════════════════════════════════════════════════════
```

### 4. **Gráficos (Pandas + Matplotlib)**
- Boxplot das distribuições mensais
- Histogram com densidade (KDE)
- Saldo mensal em barras
- Saldo acumulado ao longo do tempo

---

## 🛠️ Tecnologias Utilizadas

### Versão Nativa (desafio-final.ipynb)
- **Python 3.10+**
- `csv` - Leitura estruturada de CSV
- `datetime` - Manipulação de datas
- `json` - Serialização de dados
- `logging` - Rastreamento de eventos

### Versão Com Pandas (desafio-final-pandas.ipynb)
- **Python 3.10+**
- `pandas` - Manipulação vetorizada de dados
- `seaborn` - Visualizações estatísticas
- `matplotlib` - Geração de gráficos
- `numpy` - Operações numéricas

---

##  Regras de Validação

| Campo | Regra | Ação |
|-------|-------|------|
| **id** | Numérico e obrigatório | Descartado se inválido |
| **cliente_id** | Não vazio | Descartado se vazio |
| **data** | Formato AAAA-MM-DD | Descartado se inválido |
| **tipo** | "credito" ou "debito" | Normalizado para minúsculas |
| **valor** | Numérico e > 0 | Descartado se inválido |

Cada descarte é registrado em log para auditoria. O processamento continua mesmo com erros em linhas individuais (nunca interrompe abruptamente).

---

## 🎓 Conceitos Demonstrados

Fundamentos práticos de Python aplicados à análise de dados:
- Funções e organização modular
- Tratamento robusto de erros
- Manipulação de arquivos (CSV, JSON)
- Trabalho com datas e períodos temporais
- Estruturas de repetição e lógica condicional
- Uso de bibliotecas profissionais (Pandas, Matplotlib, Seaborn)
- Análise estatística de dados

---

---

## 📝 Requisitos Técnicos

- **Python 3.10+**
- Google Colab (recomendado - já inclui todas as bibliotecas)
- Jupyter Notebook local ou IPython
- Pandas, Seaborn, Matplotlib (instaláveis via `pip install pandas seaborn matplotlib`)

---

##  Licença

Projeto educacional - Rocketseat

---

**Desenvolvido com ❤️ como projeto final da Pós-Graduação em IA e Automação**
