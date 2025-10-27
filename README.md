# Desafio DAX - Star Schema para Análise Financeira 📊

## 📋 Descrição do Projeto

Este projeto implementa um **esquema estrela (Star Schema)** para análise de dados financeiros, transformando uma única tabela "Financial Sample" em um modelo dimensional otimizado para análise no Power BI.

## 🎯 Objetivo

Criar um modelo de dados dimensional a partir do arquivo `Financial Sample.csv`, organizando as informações em tabelas de dimensão e fato para facilitar análises e relatórios.

## 📊 Estrutura do Star Schema

### Tabelas Criadas:

```
┌─────────────────┐
│  D_Calendário   │
└────────┬────────┘
         │
         │
┌────────┴────────┐     ┌──────────────────┐
│   D_Produtos    │────▶│ D_Produtos_Det.  │
└────────┬────────┘     └──────────────────┘
         │
         │
         ▼
   ┌─────────────┐       ┌──────────────┐
   │  F_Vendas   │◀──────│ D_Descontos  │
   └─────────────┘       └──────────────┘
         ▲
         │
         │
   ┌─────┴──────┐
   │ D_Detalhes │
   └────────────┘
```

---

## 🔧 Passo a Passo - Power Query

### 1️⃣ **Criar Tabela de Backup (Financials_origem)**

**Objetivo:** Manter uma cópia oculta da tabela original para referência.

**Passos:**
1. Carregue o arquivo `Financial Sample.csv` no Power BI
2. No Power Query, clique com botão direito na tabela `Financial Sample`
3. Selecione **"Referência"** ou **"Duplicar"**
4. Renomeie para `Financials_origem`
5. Clique com botão direito → **"Habilitar carregamento"** (desmarcar)
6. Feche e aplique

**Resultado:** Tabela de backup oculta que não aparecerá no modelo.

---

### 2️⃣ **Criar D_Produtos (Dimensão de Produtos)**

**Objetivo:** Agregar informações estatísticas por produto.

**Colunas:**
- `ID_produto` (índice único)
- `Produto` (nome do produto)
- `Média de Unidades Vendidas`
- `Média do valor de vendas`
- `Mediana do valor de vendas`
- `Valor máximo de Venda`
- `Valor mínimo de Venda`

**Passos no Power Query:**

1. **Criar referência** da tabela `Financials_origem`
2. Renomear para `D_Produtos`
3. Ir em **"Transformar" → "Agrupar Por"**
4. Configurar:
   - **Agrupar por:** `Product`
   - **Operações avançadas:**

```
Nome da nova coluna          | Operação | Coluna
---------------------------------------------------------
Média de Unidades Vendidas   | Média    | Units Sold
Média do valor de vendas     | Média    | Sale Price
Mediana do valor de vendas   | Mediana  | Sale Price
Valor máximo de Venda        | Máx      | Sale Price
Valor mínimo de Venda        | Min      | Sale Price
```

5. **Adicionar Coluna de Índice** para criar `ID_produto`:
   - Ir em **"Adicionar Coluna" → "Coluna de Índice" → "De 0"**
   - Renomear para `ID_produto`

6. **Reordenar colunas:**
   - `ID_produto`
   - `Product`
   - Demais colunas de agregação

7. Fechar e aplicar

**Fórmula M (exemplo do agrupamento):**
```m
= Table.Group(Financials_origem, {"Product"}, {
    {"Média de Unidades Vendidas", each List.Average([Units Sold]), type number},
    {"Média do valor de vendas", each List.Average([Sale Price]), type number},
    {"Mediana do valor de vendas", each List.Median([Sale Price]), type number},
    {"Valor máximo de Venda", each List.Max([Sale Price]), type number},
    {"Valor mínimo de Venda", each List.Min([Sale Price]), type number}
})
```

---

### 3️⃣ **Criar D_Produtos_Detalhes (Dimensão Detalhes do Produto)**

**Objetivo:** Armazenar informações detalhadas de cada transação de produto.

**Colunas:**
- `ID_produto` (FK para D_Produtos)
- `Produto`
- `Discount Band`
- `Sale Price`
- `Units Sold`
- `Manufacturing Price`

**Passos:**

1. **Criar referência** da tabela `Financials_origem`
2. Renomear para `D_Produtos_Detalhes`
3. **Selecionar apenas as colunas necessárias:**
   - `Product`
   - `Discount Band`
   - `Sale Price`
   - `Units Sold`
   - `Manufacturing Price`

4. **Adicionar Coluna Condicional** para criar `ID_produto`:
   - Ir em **"Adicionar Coluna" → "Coluna Condicional"**
   - Nome: `ID_produto`
   - Condições:

```
Se Product = "Carretera" Então 0
Se Product = "Montana" Então 1
Se Product = "Paseo" Então 2
Se Product = "Velo" Então 3
Se Product = "VTT" Então 4
Se Product = "Amarilla" Então 5
Senão null
```

5. **Reordenar colunas:**
   - `ID_produto`
   - `Produto`
   - `Discount Band`
   - `Sale Price`
   - `Units Sold`
   - `Manufacturing Price`

6. Fechar e aplicar

---

### 4️⃣ **Criar D_Descontos (Dimensão de Descontos)**

**Objetivo:** Gerenciar informações de descontos.

**Colunas:**
- `ID_produto`
- `Produto`
- `Discount Band`
- `Discount` (percentual)

**Passos:**

1. **Criar referência** da tabela `Financials_origem`
2. Renomear para `D_Descontos`
3. **Selecionar colunas:**
   - `Product`
   - `Discount Band`
   - `Discounts`

4. **Remover duplicatas:**
   - Selecionar as 3 colunas
   - Ir em **"Remover Linhas" → "Remover Duplicatas"**

5. **Adicionar coluna condicional** `ID_produto` (mesmo processo do passo 3)

6. **Adicionar coluna calculada** para extrair percentual de desconto:
   - Nome: `Discount`
   - Fórmula: extrair valor numérico do campo `Discounts`

7. **Reordenar colunas:**
   - `ID_produto`
   - `Produto`
   - `Discount Band`
   - `Discount`

8. Fechar e aplicar

---

### 5️⃣ **Criar D_Detalhes (Dimensão de Detalhes Complementares)**

**Objetivo:** Armazenar informações não contempladas nas outras dimensões.

**Colunas:**
- `ID_Detalhe` (chave primária)
- `Segment` (segmento de mercado)
- `Country` (país)

**Passos:**

1. **Criar referência** da tabela `Financials_origem`
2. Renomear para `D_Detalhes`
3. **Selecionar colunas:**
   - `Segment`
   - `Country`

4. **Remover duplicatas** para obter combinações únicas

5. **Adicionar Coluna de Índice:**
   - **"Adicionar Coluna" → "Coluna de Índice" → "De 1"**
   - Renomear para `ID_Detalhe`

6. **Reordenar colunas:**
   - `ID_Detalhe`
   - `Segment`
   - `Country`

7. Fechar e aplicar

---

### 6️⃣ **Criar F_Vendas (Tabela Fato)**

**Objetivo:** Tabela principal com medidas e chaves estrangeiras.

**Colunas:**
- `SK_ID` (Surrogate Key - chave única)
- `ID_Produto` (FK)
- `Produto`
- `Units Sold`
- `Sale Price`
- `Discount Band`
- `Segment`
- `Country`
- `Sales` (valor de vendas)
- `Profit` (lucro)
- `Date` (data)
- `Gross Sales`
- `COGS` (Custo dos produtos vendidos)
- `Manufacturing Price`

**Passos:**

1. **Criar referência** da tabela `Financials_origem`
2. Renomear para `F_Vendas`
3. **Selecionar todas as colunas relevantes**

4. **Adicionar coluna de índice** `SK_ID`:
   - **"Adicionar Coluna" → "Coluna de Índice" → "De 1"**
   - Renomear para `SK_ID`

5. **Adicionar coluna condicional** `ID_Produto` (mesmo processo anterior)

6. **Limpar e formatar dados:**
   - Converter tipos de dados corretos (números, datas, textos)
   - Remover espaços extras
   - Tratar valores nulos

7. **Reordenar colunas** (SK_ID primeiro, depois chaves estrangeiras)

8. Fechar e aplicar

---

### 7️⃣ **Criar D_Calendário (Dimensão Calendário com DAX)**

**Objetivo:** Criar uma tabela de calendário usando DAX.

**Passos:**

1. No Power BI (não no Power Query), vá em **"Modelagem" → "Nova Tabela"**
2. Insira a seguinte fórmula DAX:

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
    "Ano-Mês", FORMAT([Date], "YYYY-MM")
)
```

**Colunas geradas:**
- `Date` (chave primária)
- `Ano`
- `Mês`
- `Nome do Mês`
- `Trimestre`
- `Dia da Semana`
- `Nome do Dia`
- `Ano-Mês`

**Marcar como Tabela de Data:**
1. Selecione a tabela `D_Calendário`
2. Vá em **"Modelagem" → "Marcar como Tabela de Datas"**
3. Selecione a coluna `Date`

---

## 🔗 Relacionamentos entre Tabelas

Configure os relacionamentos no modelo do Power BI:

### **Relacionamentos a Criar:**

```
D_Calendário[Date] ──► (1:N) ──► F_Vendas[Date]

D_Produtos[ID_produto] ──► (1:N) ──► F_Vendas[ID_Produto]

D_Produtos[ID_produto] ──► (1:N) ──► D_Produtos_Detalhes[ID_produto]

D_Descontos[ID_produto] ──► (1:N) ──► F_Vendas[ID_Produto]

D_Detalhes[Segment + Country] ──► (N:1) ──► F_Vendas[Segment + Country]
```

**Configuração:**
- Cardinalidade: Muitos para Um (N:1) ou Um para Muitos (1:N)
- Direção do filtro cruzado: Única
- Tornar relacionamento ativo

---

## 📐 Funções DAX Utilizadas

### **1. Tabela Calendário (CALENDAR)**

```dax
D_Calendário = 
CALENDAR(DATE(2013, 1, 1), DATE(2014, 12, 31))
```

### **2. Colunas Calculadas (ADDCOLUMNS)**

```dax
D_Calendário = 
ADDCOLUMNS(
    CALENDAR(DATE(2013, 1, 1), DATE(2014, 12, 31)),
    "Ano", YEAR([Date]),
    "Mês", MONTH([Date])
)
```

### **3. Medidas Úteis para Análise**

#### **Total de Vendas**
```dax
Total Vendas = SUM(F_Vendas[Sales])
```

#### **Total de Lucro**
```dax
Total Lucro = SUM(F_Vendas[Profit])
```

#### **Margem de Lucro %**
```dax
Margem Lucro % = 
DIVIDE(
    SUM(F_Vendas[Profit]), 
    SUM(F_Vendas[Sales]), 
    0
) * 100
```

#### **Quantidade Vendida**
```dax
Qtd Vendida = SUM(F_Vendas[Units Sold])
```

#### **Ticket Médio**
```dax
Ticket Médio = 
DIVIDE(
    SUM(F_Vendas[Sales]), 
    SUM(F_Vendas[Units Sold]), 
    0
)
```

#### **Vendas Ano Anterior**
```dax
Vendas Ano Anterior = 
CALCULATE(
    [Total Vendas],
    SAMEPERIODLASTYEAR(D_Calendário[Date])
)
```

#### **Crescimento % YoY**
```dax
Crescimento YoY % = 
VAR VendasAtual = [Total Vendas]
VAR VendasAnoAnterior = [Vendas Ano Anterior]
RETURN
    DIVIDE(
        VendasAtual - VendasAnoAnterior,
        VendasAnoAnterior,
        0
    ) * 100
```

---

## ✅ Checklist de Implementação

- [ ] Carregar arquivo `Financial Sample.csv` no Power BI
- [ ] Criar tabela `Financials_origem` (backup oculto)
- [ ] Criar dimensão `D_Produtos` com agregações
- [ ] Criar dimensão `D_Produtos_Detalhes`
- [ ] Criar dimensão `D_Descontos`
- [ ] Criar dimensão `D_Detalhes`
- [ ] Criar tabela fato `F_Vendas`
- [ ] Criar dimensão `D_Calendário` com DAX
- [ ] Configurar relacionamentos entre tabelas
- [ ] Criar medidas DAX essenciais
- [ ] Validar o modelo (visualizar diagrama)
- [ ] Salvar arquivo `.pbix`
- [ ] Exportar imagem do esquema estrela
- [ ] Atualizar README.md com prints do projeto
- [ ] Fazer commit no GitHub

---

## 📸 Documentação Visual

### **Star Schema - Diagrama do Modelo**

(Salve uma captura de tela do modelo de dados do Power BI aqui)

![Star Schema](./star_schema.png)

### **Exemplo de Dashboard**

(Adicione screenshots dos dashboards criados)

---

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop**
- **Power Query (M Language)**
- **DAX (Data Analysis Expressions)**
- **CSV (Fonte de dados)**

---

## 📚 Conceitos Aplicados

### **Star Schema (Esquema Estrela)**
Modelo dimensional onde:
- **Tabela Fato** (centro): contém métricas e chaves estrangeiras
- **Tabelas Dimensão** (pontas): contêm atributos descritivos

### **Vantagens do Star Schema:**
✅ Consultas mais rápidas  
✅ Facilita análises OLAP  
✅ Modelo intuitivo para usuários  
✅ Otimizado para BI e relatórios  

### **ETL com Power Query**
- **Extract:** Importação do CSV
- **Transform:** Limpeza, agregações, criação de índices
- **Load:** Carregamento no modelo

---

## 🚀 Como Usar Este Projeto

1. **Clone o repositório:**
```bash
git clone [seu-repositorio-github]
```

2. **Abra o Power BI Desktop**

3. **Siga o passo a passo** descrito neste README

4. **Ou abra diretamente** o arquivo `.pbix` (se disponível)

---

## 📝 Notas Importantes

### **Tratamento de Dados:**
- O arquivo CSV usa **ponto e vírgula (;)** como separador
- Valores monetários usam formato brasileiro (R$)
- Datas no formato DD/MM/YYYY
- Alguns campos têm espaços extras que precisam ser removidos

### **Dicas de Performance:**
- Ocultar tabelas intermediárias e de backup
- Usar relacionamentos unidirecionais sempre que possível
- Evitar colunas calculadas quando medidas são suficientes
- Usar tipos de dados adequados (inteiro para IDs, decimal para valores)

---

## 👨‍💻 Autor

**[Ronaldo Melo]**
- GitHub: https://github.com/RonaldoSMelo
- LinkedIn: https://www.linkedin.com/in/ronaldo-melo-055732297/

---

## 📄 Licença

Este projeto foi desenvolvido como parte do desafio de projeto da [DIO - Digital Innovation One].

---

## 🎓 Aprendizados

Durante este projeto, foram aplicados conhecimentos de:
- Modelagem dimensional (Star Schema)
- Power Query e linguagem M
- DAX (Data Analysis Expressions)
- Relacionamentos entre tabelas
- Agregações e transformações de dados
- Boas práticas de BI

---

**⭐ Se este projeto foi útil para você, não esqueça de dar uma estrela no GitHub!**

