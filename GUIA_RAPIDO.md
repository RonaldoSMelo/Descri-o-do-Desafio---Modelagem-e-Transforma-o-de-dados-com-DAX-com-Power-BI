# 🚀 Guia Rápido - Star Schema

## ⚡ Ordem de Execução

### 1. Power Query (Criar Tabelas)
```
1. Financials_origem (backup oculto)
2. D_Produtos (agregação por produto)
3. D_Produtos_Detalhes (detalhes transacionais)
4. D_Descontos (informações de desconto)
5. D_Detalhes (segmento + país)
6. F_Vendas (tabela fato principal)
```

### 2. DAX (Criar Calendário)
```
7. D_Calendário (nova tabela com DAX)
```

### 3. Modelagem (Relacionamentos)
```
8. Configurar relacionamentos entre tabelas
9. Marcar D_Calendário como tabela de datas
```

---

## 📊 Estrutura das Tabelas

### 🔹 D_Produtos
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID_produto | Inteiro | PK - Índice de 0 a 5 |
| Product | Texto | Nome do produto |
| Média de Unidades Vendidas | Decimal | AVG(Units Sold) |
| Média do valor de vendas | Decimal | AVG(Sale Price) |
| Mediana do valor de vendas | Decimal | MEDIAN(Sale Price) |
| Valor máximo de Venda | Decimal | MAX(Sale Price) |
| Valor mínimo de Venda | Decimal | MIN(Sale Price) |

**Power Query:** Agrupar por `Product` com agregações

---

### 🔹 D_Produtos_Detalhes
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID_produto | Inteiro | FK |
| Produto | Texto | Nome do produto |
| Discount Band | Texto | Faixa de desconto |
| Sale Price | Decimal | Preço de venda |
| Units Sold | Decimal | Unidades vendidas |
| Manufacturing Price | Decimal | Custo de manufatura |

**Power Query:** Selecionar colunas + adicionar coluna condicional para ID

---

### 🔹 D_Descontos
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID_produto | Inteiro | FK |
| Produto | Texto | Nome do produto |
| Discount Band | Texto | Faixa de desconto |
| Discount | Decimal | Percentual de desconto |

**Power Query:** Selecionar colunas + remover duplicatas

---

### 🔹 D_Detalhes
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| ID_Detalhe | Inteiro | PK - Índice de 1 |
| Segment | Texto | Segmento de mercado |
| Country | Texto | País |

**Power Query:** Selecionar colunas + remover duplicatas + adicionar índice

---

### 🔹 F_Vendas (Tabela Fato)
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| SK_ID | Inteiro | PK - Surrogate Key |
| ID_Produto | Inteiro | FK |
| Produto | Texto | Nome do produto |
| Units Sold | Decimal | Unidades vendidas |
| Sale Price | Decimal | Preço de venda |
| Discount Band | Texto | Faixa de desconto |
| Segment | Texto | Segmento |
| Country | Texto | País |
| Sales | Decimal | Valor de vendas |
| Profit | Decimal | Lucro |
| Date | Data | Data da transação |
| Gross Sales | Decimal | Vendas brutas |
| COGS | Decimal | Custo dos produtos |
| Manufacturing Price | Decimal | Custo de manufatura |

**Power Query:** Manter todas as colunas + adicionar SK_ID e ID_Produto

---

### 🔹 D_Calendário
| Coluna | Tipo | Descrição |
|--------|------|-----------|
| Date | Data | PK - Data única |
| Ano | Inteiro | Ano |
| Mês | Inteiro | Número do mês |
| Nome do Mês | Texto | Nome do mês |
| Trimestre | Texto | Trimestre (T1, T2...) |
| Dia da Semana | Inteiro | Dia da semana (1-7) |
| Nome do Dia | Texto | Nome do dia |
| Ano-Mês | Texto | Formato YYYY-MM |

**DAX:** Usar função CALENDAR() + ADDCOLUMNS()

---

## 🔗 Relacionamentos

```
┌─────────────────┐
│  D_Calendário   │
│  [Date] (PK)    │
└────────┬────────┘
         │ 1
         │
         │ N
    ┌────▼──────────┐
    │   F_Vendas    │
    │   [Date] (FK) │
    │[ID_Produto]   │
    │   [SK_ID]     │
    └────┬──────────┘
         │ N
         │
         │ 1
┌────────▼──────────┐
│   D_Produtos      │
│[ID_produto] (PK)  │
└───────────────────┘
```

### Configurar:
1. D_Calendário[Date] → F_Vendas[Date] **(1:N)**
2. D_Produtos[ID_produto] → F_Vendas[ID_Produto] **(1:N)**
3. D_Produtos[ID_produto] → D_Produtos_Detalhes[ID_produto] **(1:N)**

---

## 🎯 Índices de Produtos (Coluna Condicional)

```
Carretera → 0
Montana   → 1
Paseo     → 2
Velo      → 3
VTT       → 4
Amarilla  → 5
```

**Como fazer no Power Query:**
1. Adicionar Coluna → Coluna Condicional
2. Nome: `ID_produto`
3. Se `Product` = "Carretera" Então 0
4. Repetir para todos os produtos

---

## 📝 Checklist Rápido

### Power Query ✅
- [ ] Criar `Financials_origem` (ocultar)
- [ ] Criar `D_Produtos` (Agrupar por Product)
- [ ] Criar `D_Produtos_Detalhes` (Selecionar colunas)
- [ ] Criar `D_Descontos` (Remover duplicatas)
- [ ] Criar `D_Detalhes` (Segment + Country)
- [ ] Criar `F_Vendas` (Adicionar SK_ID)
- [ ] Adicionar coluna condicional `ID_produto` onde necessário
- [ ] Fechar e Aplicar

### DAX ✅
- [ ] Criar tabela `D_Calendário`
- [ ] Marcar como Tabela de Datas
- [ ] Criar medida `Total Vendas`
- [ ] Criar medida `Total Lucro`
- [ ] Criar medida `Margem de Lucro %`
- [ ] Criar medidas de Time Intelligence

### Modelagem ✅
- [ ] Relacionamento: D_Calendário → F_Vendas
- [ ] Relacionamento: D_Produtos → F_Vendas
- [ ] Relacionamento: D_Produtos → D_Produtos_Detalhes
- [ ] Verificar cardinalidade (1:N)
- [ ] Definir direção do filtro

### Visualização ✅
- [ ] Criar dashboard de vendas
- [ ] Adicionar slicers (Ano, Produto, País)
- [ ] Adicionar KPIs principais
- [ ] Exportar imagem do esquema estrela

### GitHub ✅
- [ ] Salvar arquivo `.pbix`
- [ ] Tirar print do Star Schema
- [ ] Atualizar README.md
- [ ] Commit e Push

---

## ⚡ Comandos Power Query Úteis

### Agrupar Por (Group By)
```
Página Inicial → Agrupar Por → Avançado
```

### Adicionar Coluna de Índice
```
Adicionar Coluna → Coluna de Índice → De 0 ou De 1
```

### Adicionar Coluna Condicional
```
Adicionar Coluna → Coluna Condicional
```

### Remover Duplicatas
```
Selecionar colunas → Página Inicial → Remover Linhas → Remover Duplicatas
```

### Ocultar Tabela
```
Botão direito na tabela → Habilitar carregamento (desmarcar)
```

---

## 🎨 Medidas DAX Essenciais

```dax
// Básicas
Total Vendas = SUM(F_Vendas[Sales])
Total Lucro = SUM(F_Vendas[Profit])

// Análise
Margem de Lucro % = DIVIDE([Total Lucro], [Total Vendas], 0) * 100
Ticket Médio = DIVIDE([Total Vendas], SUM(F_Vendas[Units Sold]), 0)

// Time Intelligence
Vendas Ano Anterior = CALCULATE([Total Vendas], SAMEPERIODLASTYEAR(D_Calendário[Date]))
Crescimento YoY % = DIVIDE([Total Vendas] - [Vendas Ano Anterior], [Vendas Ano Anterior], 0) * 100
```

---

## 🆘 Problemas Comuns

### ❌ Relacionamento não funciona
- Verificar se os tipos de dados são iguais
- Confirmar cardinalidade (1:N)
- Checar se não há valores nulos

### ❌ Data não funciona como dimensão
- Marcar D_Calendário como Tabela de Datas
- Verificar formato da coluna Date

### ❌ Medida retorna erro
- Verificar nomes das tabelas/colunas
- Usar DIVIDE() em vez de divisão direta
- Adicionar tratamento de erro com BLANK() ou 0

### ❌ Coluna condicional não cria ID correto
- Verificar espaços nos nomes dos produtos
- Usar TRIM() para remover espaços extras
- Conferir se todos os produtos estão mapeados

---

## 📚 Recursos

- [DAX Guide](https://dax.guide)
- [Power Query M Reference](https://learn.microsoft.com/power-query/power-query-formula-language)
- [Star Schema Guide](https://learn.microsoft.com/power-bi/guidance/star-schema)

---

**💪 Boa sorte no desafio!**

