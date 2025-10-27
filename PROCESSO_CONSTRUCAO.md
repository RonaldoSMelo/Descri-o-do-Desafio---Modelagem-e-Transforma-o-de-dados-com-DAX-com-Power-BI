# 📐 Processo de Construção do Star Schema

## 🎯 Objetivo do Projeto

Transformar a tabela única `Financial Sample.csv` em um modelo dimensional (Star Schema) otimizado para análises de Business Intelligence no Power BI.

---

## 📊 Análise Inicial dos Dados

### Estrutura Original
A tabela `Financial Sample.csv` contém **702 registros** com as seguintes colunas:

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Segment | Texto | Segmento de mercado |
| Country | Texto | País |
| Product | Texto | Nome do produto |
| Discount Band | Texto | Faixa de desconto |
| Units Sold | Numérico | Unidades vendidas |
| Manufacturing Price | Moeda | Custo de manufatura |
| Sale Price | Moeda | Preço de venda |
| Gross Sales | Moeda | Vendas brutas |
| Discounts | Moeda | Descontos aplicados |
| Sales | Moeda | Vendas líquidas |
| COGS | Moeda | Custo dos produtos vendidos |
| Profit | Moeda | Lucro |
| Date | Data | Data da transação |
| Month Number | Inteiro | Número do mês |
| Month Name | Texto | Nome do mês |
| Year | Inteiro | Ano |

### Características Identificadas
- ✅ Dados transacionais (nível de detalhe: venda individual)
- ✅ Período: 2013-2014
- ✅ 6 produtos distintos: Carretera, Montana, Paseo, Velo, VTT, Amarilla
- ✅ Múltiplos países e segmentos de mercado
- ✅ Informações redundantes em colunas de data

---

## 🏗️ Arquitetura do Star Schema

### Decisões de Modelagem

#### 1. **Separação de Dimensões**
**Motivo:** Normalizar dados repetitivos e facilitar análises segmentadas

- **D_Produtos:** Agregações estatísticas por produto
- **D_Produtos_Detalhes:** Detalhes transacionais de produtos
- **D_Descontos:** Informações de políticas de desconto
- **D_Detalhes:** Dimensões de negócio (Segmento + País)
- **D_Calendário:** Dimensão de tempo padronizada

#### 2. **Criação da Tabela Fato**
**Motivo:** Centralizar métricas e chaves estrangeiras

- **F_Vendas:** Todas as medidas numéricas + FKs para dimensões

#### 3. **Estratégia de Chaves**
- **Surrogate Keys (SK):** Criadas com índices sequenciais
- **Natural Keys:** Mantidas para referência (nome do produto)
- **Foreign Keys:** Relacionam fato com dimensões

---

## 🔨 Etapas de Construção

### **FASE 1: Preparação dos Dados (Power Query)**

#### Etapa 1.1 - Importação e Backup
```
1. Importar Financial Sample.csv no Power BI
2. Ajustar separador (ponto e vírgula)
3. Promover primeira linha como cabeçalho
4. Criar duplicata → Renomear para "Financials_origem"
5. Ocultar tabela de backup (desmarcar "Habilitar carregamento")
```

**Resultado:** Tabela original protegida para referência futura

---

#### Etapa 1.2 - Criação da Dimensão D_Produtos
```
1. Criar referência de Financials_origem
2. Renomear para "D_Produtos"
3. Selecionar coluna "Product"
4. Agrupar Por → Modo Avançado:
   - Agrupar por: Product
   - Agregações:
     * Média de Unidades Vendidas: MÉDIA(Units Sold)
     * Média do valor de vendas: MÉDIA(Sale Price)
     * Mediana do valor de vendas: MEDIANA(Sale Price)
     * Valor máximo de Venda: MÁX(Sale Price)
     * Valor mínimo de Venda: MIN(Sale Price)
5. Adicionar Coluna de Índice (De 0) → Renomear para "ID_produto"
6. Reordenar colunas: ID_produto em primeiro
```

**Resultado:** 6 linhas (uma por produto) com estatísticas agregadas

**Transformações M aplicadas:**
```m
= Table.Group(
    Financials_origem, 
    {"Product"}, 
    {
        {"Média de Unidades Vendidas", each List.Average([Units Sold]), type number},
        {"Média do valor de vendas", each List.Average([Sale Price]), type number},
        {"Mediana do valor de vendas", each List.Median([Sale Price]), type number},
        {"Valor máximo de Venda", each List.Max([Sale Price]), type number},
        {"Valor mínimo de Venda", each List.Min([Sale Price]), type number}
    }
)
```

---

#### Etapa 1.3 - Criação da Dimensão D_Produtos_Detalhes
```
1. Criar referência de Financials_origem
2. Renomear para "D_Produtos_Detalhes"
3. Selecionar apenas colunas necessárias:
   - Product
   - Discount Band
   - Sale Price
   - Units Sold
   - Manufacturing Price
4. Adicionar Coluna Condicional → "ID_produto":
   Se Product = "Carretera" Então 0
   Se Product = "Montana" Então 1
   Se Product = "Paseo" Então 2
   Se Product = "Velo" Então 3
   Se Product = "VTT" Então 4
   Se Product = "Amarilla" Então 5
5. Reordenar colunas
6. Renomear "Product" para "Produto"
```

**Resultado:** Tabela com detalhes transacionais por produto

**Justificativa:** Manter granularidade de preços e quantidades diferentes por transação

---

#### Etapa 1.4 - Criação da Dimensão D_Descontos
```
1. Criar referência de Financials_origem
2. Renomear para "D_Descontos"
3. Selecionar colunas:
   - Product
   - Discount Band
   - Discounts
4. Remover linhas duplicadas (todas as 3 colunas selecionadas)
5. Adicionar coluna condicional "ID_produto" (mesmo processo anterior)
6. Adicionar coluna calculada "Discount" (converter valor texto para número se necessário)
7. Reordenar colunas
```

**Resultado:** Combinações únicas de produtos e faixas de desconto

**Benefício:** Análise de políticas de desconto por produto

---

#### Etapa 1.5 - Criação da Dimensão D_Detalhes
```
1. Criar referência de Financials_origem
2. Renomear para "D_Detalhes"
3. Selecionar colunas:
   - Segment
   - Country
4. Remover linhas duplicadas
5. Adicionar Coluna de Índice (De 1) → Renomear para "ID_Detalhe"
6. Reordenar: ID_Detalhe, Segment, Country
```

**Resultado:** ~20-30 combinações únicas de Segmento + País

**Justificativa:** Dimensão para análises geográficas e por segmento de mercado

---

#### Etapa 1.6 - Criação da Tabela Fato F_Vendas
```
1. Criar referência de Financials_origem
2. Renomear para "F_Vendas"
3. Adicionar Coluna de Índice (De 1) → Renomear para "SK_ID"
4. Adicionar Coluna Condicional "ID_Produto" (mapeamento de produtos)
5. Selecionar e reordenar colunas:
   - SK_ID (primeiro)
   - ID_Produto (FK)
   - Produto
   - Units Sold
   - Sale Price
   - Discount Band
   - Segment
   - Country
   - Sales
   - Profit
   - Date
   - Gross Sales
   - COGS
   - Manufacturing Price
   - Discounts
6. Remover colunas desnecessárias (Month Number, Month Name, Year - redundantes com Date)
7. Limpar espaços extras (Transform → Format → Trim)
8. Validar tipos de dados:
   - Números: decimal/inteiro
   - Datas: Date
   - Textos: Text
```

**Resultado:** 702 linhas (todas as transações) com métricas e FKs

**Características:**
- Tabela desnormalizada para performance
- Contém medidas aditivas (Sales, Profit, Units Sold)
- Chaves estrangeiras para relacionamentos

---

### **FASE 2: Modelagem com DAX**

#### Etapa 2.1 - Criação da Dimensão D_Calendário
```dax
D_Calendário = 
ADDCOLUMNS(
    CALENDAR(
        DATE(2013, 1, 1), 
        DATE(2014, 12, 31)
    ),
    "Ano", YEAR([Date]),
    "Mês", MONTH([Date]),
    "Nome do Mês", FORMAT([Date], "MMMM"),
    "Trimestre", "T" & QUARTER([Date]),
    "Dia da Semana", WEEKDAY([Date], 2),
    "Nome do Dia", FORMAT([Date], "DDDD"),
    "Ano-Mês", FORMAT([Date], "YYYY-MM"),
    "Semestre", "S" & IF(MONTH([Date]) <= 6, 1, 2)
)
```

**Configuração adicional:**
1. Selecionar tabela D_Calendário
2. Modelagem → Marcar como Tabela de Datas
3. Selecionar coluna "Date"

**Resultado:** 730 dias (2 anos completos) com atributos hierárquicos

**Benefícios:**
- Time Intelligence (YoY, MoM, YTD)
- Hierarquias de data (Ano → Trimestre → Mês → Dia)
- Análises temporais consistentes

---

#### Etapa 2.2 - Criação de Medidas DAX

**Medidas Básicas:**
```dax
Total Vendas = SUM(F_Vendas[Sales])
Total Lucro = SUM(F_Vendas[Profit])
Total Unidades = SUM(F_Vendas[Units Sold])
```

**Medidas de Análise:**
```dax
Margem de Lucro % = 
DIVIDE([Total Lucro], [Total Vendas], 0) * 100

Ticket Médio = 
DIVIDE([Total Vendas], [Total Unidades], 0)
```

**Time Intelligence:**
```dax
Vendas Ano Anterior = 
CALCULATE([Total Vendas], SAMEPERIODLASTYEAR(D_Calendário[Date]))

Crescimento YoY % = 
DIVIDE([Total Vendas] - [Vendas Ano Anterior], [Vendas Ano Anterior], 0) * 100
```

---

### **FASE 3: Relacionamentos**

#### Etapa 3.1 - Configuração dos Relacionamentos

```
1. Ir para a Visualização de Modelo (Ícone à esquerda)
2. Criar relacionamentos arrastando campos:

   a) D_Calendário[Date] → F_Vendas[Date]
      - Cardinalidade: Um para Muitos (1:N)
      - Direção do filtro: Única (D_Calendário → F_Vendas)
      - Relacionamento ativo: Sim

   b) D_Produtos[ID_produto] → F_Vendas[ID_Produto]
      - Cardinalidade: Um para Muitos (1:N)
      - Direção do filtro: Única
      - Relacionamento ativo: Sim

   c) D_Produtos[ID_produto] → D_Produtos_Detalhes[ID_produto]
      - Cardinalidade: Um para Muitos (1:N)
      - Direção do filtro: Única
      - Relacionamento ativo: Sim

3. Organizar layout do diagrama:
   - D_Calendário: Topo
   - F_Vendas: Centro
   - Dimensões: Ao redor da fato
```

**Resultado:** Star Schema visual com tabela fato no centro

---

#### Etapa 3.2 - Validação do Modelo
```
✅ Verificar relacionamentos ativos
✅ Confirmar cardinalidades corretas (1:N)
✅ Testar filtros cruzados
✅ Validar integridade referencial (sem valores órfãos)
✅ Performance: preferir relacionamentos únicos bidirecionais apenas quando necessário
```

---

## 📊 Diagrama Final do Star Schema

```
                    ┌─────────────────────────┐
                    │    D_Calendário         │
                    │  ─────────────────────  │
                    │  🔑 Date (PK)           │
                    │     Ano                 │
                    │     Mês                 │
                    │     Nome do Mês         │
                    │     Trimestre           │
                    │     Dia da Semana       │
                    └──────────┬──────────────┘
                               │
                               │ 1:N
                               │
┌─────────────────────┐        │        ┌──────────────────────────┐
│   D_Produtos        │        │        │  D_Produtos_Detalhes     │
│  ─────────────────  │        │        │  ──────────────────────  │
│  🔑 ID_produto (PK) │◄───────┼────────┤  🔗 ID_produto (FK)      │
│     Produto         │  1:N   │        │     Produto              │
│     Média Unidades  │        │        │     Discount Band        │
│     Média Vendas    │        │        │     Sale Price           │
│     Mediana Vendas  │        │        │     Units Sold           │
│     Valor Máx       │        │        │     Manufacturing Price  │
│     Valor Mín       │        │        └──────────────────────────┘
└──────────┬──────────┘        │
           │                   │
           │ 1:N               ▼
           │         ┌──────────────────────┐
           │         │      F_Vendas        │
           │         │  ──────────────────  │
           └────────►│  🔑 SK_ID (PK)       │
                     │  🔗 ID_Produto (FK)  │
                     │  🔗 Date (FK)        │
                     │     Produto          │
                     │     Units Sold       │
                     │     Sale Price       │◄────────┐
                     │     Sales            │         │
                     │     Profit           │         │
                     │     Gross Sales      │         │
                     │     COGS             │         │ N:1
                     │     Segment          │         │
                     │     Country          │         │
                     └──────────────────────┘         │
                                                      │
                     ┌──────────────────────┐         │
                     │    D_Descontos       │         │
                     │  ──────────────────  │         │
                     │  🔗 ID_produto (FK)  │─────────┘
                     │     Produto          │
                     │     Discount Band    │
                     │     Discount         │
                     └──────────────────────┘

                     ┌──────────────────────┐
                     │    D_Detalhes        │
                     │  ──────────────────  │
                     │  🔑 ID_Detalhe (PK)  │
                     │     Segment          │
                     │     Country          │
                     └──────────────────────┘
```

**Legenda:**
- 🔑 Primary Key (Chave Primária)
- 🔗 Foreign Key (Chave Estrangeira)
- 1:N Relacionamento Um para Muitos

---

## 🎯 Funcionalidades Implementadas

### 1. **Agregações Avançadas**
- Média, Mediana, Máximo, Mínimo por produto
- Group By com múltiplas operações

### 2. **Coluna Condicional**
- Mapeamento de produtos para IDs numéricos
- Facilita relacionamentos e ordenação

### 3. **Índices e Chaves**
- Surrogate Keys (SK_ID, ID_produto, ID_Detalhe)
- Garantem unicidade e integridade

### 4. **Dimensão Calendário**
- Criada com DAX (não Power Query)
- Suporte a Time Intelligence

### 5. **Remoção de Redundâncias**
- Eliminação de colunas duplicadas (Month Number, Month Name, Year)
- Normalização de dados repetitivos

### 6. **Otimização de Performance**
- Relacionamentos 1:N (evita muitos-para-muitos)
- Tabela de backup oculta (não carrega no modelo)
- Tipos de dados corretos

---

## 📈 Benefícios do Modelo

### Performance ⚡
- Consultas mais rápidas (modelo normalizado)
- Cache otimizado do Power BI
- Compressão VertiPaq eficiente

### Análises 📊
- Drill-down em hierarquias (Ano → Trimestre → Mês)
- Análises cruzadas (Produto × País × Tempo)
- Comparações temporais (YoY, MoM)

### Manutenção 🔧
- Fácil adição de novas dimensões
- Escalável para mais dados
- Reutilizável em outros projetos

### Business Intelligence 💼
- KPIs claros e calculáveis
- Segmentação por múltiplas dimensões
- Suporte a dashboards interativos

---

## 🔍 Validações Realizadas

### Integridade dos Dados
- ✅ Todas as chaves estrangeiras têm correspondência nas dimensões
- ✅ Sem valores nulos em chaves primárias
- ✅ Tipos de dados consistentes

### Relacionamentos
- ✅ Cardinalidade correta (1:N)
- ✅ Filtros funcionando bidirecionalmente quando necessário
- ✅ Sem relacionamentos ambíguos

### Cálculos
- ✅ Medidas retornam valores corretos
- ✅ Time Intelligence funciona com D_Calendário
- ✅ Agregações respeitam contexto de filtro

---

## 📝 Lições Aprendidas

### Power Query
1. **Agrupar Por** é poderoso para criar dimensões agregadas
2. **Coluna Condicional** simplifica mapeamentos complexos
3. **Referências** são melhores que duplicatas (economizam memória)
4. **Remover Duplicatas** é essencial para dimensões

### DAX
1. **CALENDAR()** + **ADDCOLUMNS()** cria calendários completos
2. **DIVIDE()** evita erros de divisão por zero
3. **Time Intelligence** requer tabela de datas marcada corretamente
4. **Medidas** são preferíveis a colunas calculadas (melhor performance)

### Modelagem
1. **Star Schema** simplifica consultas complexas
2. **Surrogate Keys** garantem integridade
3. **Cardinalidade 1:N** é mais eficiente que N:N
4. **Tabelas de backup** ocultas protegem dados originais

---

## 🚀 Próximos Passos (Melhorias Futuras)

### Curto Prazo
- [ ] Criar hierarquias visuais (Ano → Trimestre → Mês)
- [ ] Adicionar mais medidas de Time Intelligence
- [ ] Criar grupos de produtos (categorias)
- [ ] Implementar formatação condicional

### Médio Prazo
- [ ] Adicionar dimensão de Metas/Orçamento
- [ ] Criar tabela de parâmetros dinâmicos
- [ ] Implementar RLS (Row Level Security)
- [ ] Adicionar análise de tendências (forecasting)

### Longo Prazo
- [ ] Integrar com fontes de dados em tempo real
- [ ] Criar pipeline automático de ETL
- [ ] Implementar refresh incremental
- [ ] Publicar no Power BI Service

---

## 📚 Referências Utilizadas

- [Microsoft - Star Schema Design](https://learn.microsoft.com/power-bi/guidance/star-schema)
- [DAX Guide](https://dax.guide)
- [Power Query M Reference](https://learn.microsoft.com/powerquery-m/)
- [Ralph Kimball - Data Warehouse Toolkit](https://www.kimballgroup.com/)

---

## ✅ Conclusão

Este projeto implementou com sucesso um **Star Schema completo** a partir de uma tabela única, aplicando:

- ✅ Técnicas de ETL com Power Query
- ✅ Modelagem dimensional (Kimball)
- ✅ Criação de dimensões e fato
- ✅ DAX para calendário e medidas
- ✅ Relacionamentos otimizados
- ✅ Boas práticas de BI

O modelo está pronto para ser utilizado em dashboards de análise financeira, permitindo insights sobre vendas, lucro, produtos e desempenho ao longo do tempo.

---

**📊 Projeto desenvolvido como parte do Desafio DAX - Star Schema**

**Data:** Outubro de 2025  
**Ferramenta:** Microsoft Power BI Desktop  
**Técnicas:** Star Schema, Power Query, DAX, Modelagem Dimensional

