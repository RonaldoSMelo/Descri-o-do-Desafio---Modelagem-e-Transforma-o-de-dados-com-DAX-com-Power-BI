# 📊 Visualizações Sugeridas para o Dashboard

## 🎨 Layout Sugerido do Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│                    DASHBOARD FINANCEIRO 2013-2014               │
├─────────────────────────────────────────────────────────────────┤
│  [Filtro Ano] [Filtro Produto] [Filtro País] [Filtro Segmento] │
├──────────────┬──────────────┬──────────────┬───────────────────┤
│  💰 Total    │  📈 Lucro    │  📦 Unidades │  📊 Margem %     │
│  Vendas      │  Total       │  Vendidas    │  Lucro           │
│  R$ X.XXX.XX │  R$ X.XXX.XX │  X.XXX       │  XX.XX%          │
├──────────────┴──────────────┴──────────────┴───────────────────┤
│                                                                 │
│  📈 Vendas por Mês (Gráfico de Linha)                          │
│     ╱╲      ╱╲                                                 │
│    ╱  ╲    ╱  ╲    ╱╲                                         │
│   ╱    ╲  ╱    ╲  ╱  ╲                                        │
│  ╱      ╲╱      ╲╱    ╲                                       │
│                                                                 │
├─────────────────────────────┬───────────────────────────────────┤
│  📊 Vendas por Produto     │  🌍 Vendas por País               │
│  (Gráfico de Barras)       │  (Mapa ou Gráfico de Barras)      │
│  ████████████ Carretera    │  ████████ USA                     │
│  ██████████ Montana        │  ██████ Canada                    │
│  ████████ Paseo            │  ████ Germany                     │
│  ██████ Velo               │  ███ France                       │
│  ████ VTT                  │  ██ Mexico                        │
│  ██ Amarilla               │                                   │
├─────────────────────────────┼───────────────────────────────────┤
│  📋 Top 5 Transações       │  🎯 Margem por Segmento           │
│  (Tabela)                  │  (Gráfico de Colunas)             │
│  Produto | País | Valor    │  █████████ Government             │
│  ────────────────────────  │  ████████ Enterprise              │
│  Montana | CA | $333k      │  ███████ Midmarket                │
│  ...                       │  ██████ Small Business            │
└─────────────────────────────┴───────────────────────────────────┘
```

---

## 📊 Visualizações Detalhadas

### 1️⃣ **Cartões KPI (4 cards no topo)**

#### Configuração dos Cards:

**Card 1: Total de Vendas**
- Medida: `Total Vendas`
- Formato: Moeda (R$ #,##0.00)
- Ícone: 💰 ou 💵
- Cor de fundo: Azul escuro (#1F4788)
- Texto branco

**Card 2: Total de Lucro**
- Medida: `Total Lucro`
- Formato: Moeda
- Ícone: 📈 ou 💹
- Cor de fundo: Verde (#107C10)
- Texto branco
- Adicionar indicador de crescimento YoY

**Card 3: Total Unidades Vendidas**
- Medida: `Total Unidades Vendidas`
- Formato: Número inteiro (#,##0)
- Ícone: 📦 ou 🔢
- Cor de fundo: Roxo (#5C2D91)
- Texto branco

**Card 4: Margem de Lucro %**
- Medida: `Margem de Lucro %`
- Formato: Percentual (0.00%)
- Ícone: 📊 ou 🎯
- Cor de fundo: Laranja (#CA5010)
- Texto branco
- Formatação condicional (verde se > 30%, vermelho se < 10%)

---

### 2️⃣ **Gráfico de Linha: Vendas ao Longo do Tempo**

**Configuração:**
- **Tipo:** Gráfico de Linhas e Colunas Agrupadas
- **Eixo X:** `D_Calendário[Ano-Mês]` ou `D_Calendário[Date]`
- **Linha (Eixo Y1):** `Total Vendas`
- **Coluna (Eixo Y2):** `Total Lucro`
- **Linha de Tendência:** Adicionar linha de tendência

**Formatação:**
- Linha: Azul (#0078D4), espessura 3px
- Colunas: Verde (#107C10), transparência 70%
- Marcadores: Ativados
- Grade: Horizontal apenas
- Rótulos de dados: Nos pontos principais

**Funcionalidades:**
- Drill-down: Ano → Trimestre → Mês
- Tooltip customizado com detalhes

**Medidas adicionais para tooltip:**
```dax
Tooltip Vendas = 
"Total: " & FORMAT([Total Vendas], "R$ #,##0") & 
UNICHAR(10) & 
"Crescimento: " & FORMAT([Crescimento YoY %], "0.0%")
```

---

### 3️⃣ **Gráfico de Barras: Vendas por Produto**

**Configuração:**
- **Tipo:** Gráfico de Barras Horizontal
- **Eixo Y:** `D_Produtos[Produto]`
- **Eixo X:** `Total Vendas`
- **Ordenação:** Decrescente por Total Vendas

**Formatação:**
- Cores personalizadas por produto:
  - Carretera: Azul (#0078D4)
  - Montana: Verde (#107C10)
  - Paseo: Laranja (#CA5010)
  - Velo: Roxo (#5C2D91)
  - VTT: Vermelho (#D13438)
  - Amarilla: Amarelo (#FFB900)
- Rótulos de dados: Dentro das barras
- Barra de dados (data bars): Ativado

**Interatividade:**
- Filtro cruzado com outros visuais
- Tooltip com margem de lucro e unidades vendidas

---

### 4️⃣ **Mapa ou Gráfico: Vendas por País**

**Opção A: Mapa (Recomendado)**
- **Tipo:** Mapa de Formas (Filled Map)
- **Localização:** `F_Vendas[Country]`
- **Valores:** `Total Vendas`
- **Gradiente de cor:** Branco → Azul escuro
- **Tooltip:** Vendas, Lucro, Margem %

**Opção B: Gráfico de Barras**
- **Tipo:** Gráfico de Barras Horizontal
- **Eixo Y:** `F_Vendas[Country]`
- **Eixo X:** `Total Vendas`
- **Ordenação:** Decrescente
- **Flags:** Adicionar emojis de bandeiras se possível

**Formatação:**
- Zoom habilitado (se mapa)
- Rótulos de país sempre visíveis
- Destaque ao passar o mouse

---

### 5️⃣ **Gráfico de Colunas: Margem por Segmento**

**Configuração:**
- **Tipo:** Gráfico de Colunas Agrupadas
- **Eixo X:** `F_Vendas[Segment]`
- **Eixo Y:** `Margem de Lucro %`
- **Série secundária:** `Total Vendas` (linha)

**Formatação:**
- Colunas: Gradiente de cor baseado no valor
- Linha de meta: Adicionar linha constante em 30% (meta)
- Rótulos de dados: Acima das colunas
- Cores:
  - Government: Azul (#0078D4)
  - Enterprise: Verde (#107C10)
  - Midmarket: Laranja (#CA5010)
  - Small Business: Roxo (#5C2D91)
  - Channel Partners: Cinza (#505050)

**Medidas adicionais:**
```dax
Margem vs Meta = 
IF(
    [Margem de Lucro %] >= 30,
    "✅ Acima da Meta",
    "⚠️ Abaixo da Meta"
)
```

---

### 6️⃣ **Tabela: Top 5 Transações**

**Configuração:**
- **Tipo:** Tabela
- **Colunas:**
  1. `F_Vendas[Produto]`
  2. `F_Vendas[Country]`
  3. `F_Vendas[Date]`
  4. `F_Vendas[Sales]`
  5. `F_Vendas[Profit]`
  6. `Margem de Lucro %`

**Formatação:**
- Ordenação: Por `Sales` (decrescente)
- Limite: Top 5 (usar Filtro de N principal)
- Formatação condicional:
  - Sales: Barra de dados (azul)
  - Profit: Barra de dados (verde)
  - Margem %: Escala de cores (vermelho → amarelo → verde)
- Cabeçalhos: Negrito, fundo cinza escuro
- Linhas alternadas: Cinza claro

**Filtros:**
- Filtro Top N: `Ranking = RANKX(ALL(F_Vendas), [Total Vendas],, DESC) <= 5`

---

### 7️⃣ **Gráfico de Rosca: Distribuição de Vendas por Desconto**

**Configuração:**
- **Tipo:** Gráfico de Rosca (Donut Chart)
- **Legenda:** `F_Vendas[Discount Band]`
- **Valores:** `Total Vendas`
- **Rótulos de dados:** Percentual + Valor

**Formatação:**
- Cores:
  - None: Verde (#107C10)
  - Low: Amarelo (#FFB900)
  - Medium: Laranja (#CA5010)
  - High: Vermelho (#D13438)
- Centro do gráfico: Mostrar total de vendas
- Legenda: Abaixo do gráfico

**Medida para centro:**
```dax
Total Geral = 
"Total" & UNICHAR(10) & 
FORMAT([Total Vendas], "R$ #,##0")
```

---

### 8️⃣ **Matriz: Vendas Cruzadas (Produto × País)**

**Configuração:**
- **Tipo:** Matriz
- **Linhas:** `D_Produtos[Produto]`
- **Colunas:** `F_Vendas[Country]`
- **Valores:** `Total Vendas`
- **Totais:** Linha e coluna ativados

**Formatação:**
- Formatação condicional: Escala de cores
- Ícones: Setas (crescimento/decrescimento)
- Drill-down: Produto → Detalhes
- Expandir/Recolher: Ativado

**Estilo:**
- Grade: Linhas horizontais e verticais
- Negrito: Totais
- Destaque: Maior valor (verde), Menor valor (vermelho)

---

### 9️⃣ **Gráfico de Cascata: Construção do Lucro**

**Configuração:**
- **Tipo:** Gráfico de Cascata (Waterfall)
- **Categoria:** Etapas do lucro
- **Valores:** 
  1. Gross Sales
  2. (-) COGS
  3. (-) Discounts
  4. (=) Sales
  5. (=) Profit

**Formatação:**
- Cores:
  - Aumento: Verde (#107C10)
  - Diminuição: Vermelho (#D13438)
  - Total: Azul escuro (#1F4788)
- Rótulos: Valores em cada barra
- Conectores: Linhas pontilhadas

**Medidas necessárias:**
```dax
Gross Sales Total = SUM(F_Vendas[Gross Sales])
COGS Negativo = -SUM(F_Vendas[COGS])
Discounts Negativo = -SUM(F_Vendas[Discounts])
```

---

### 🔟 **Gráfico de Área: Evolução de Vendas vs Ano Anterior**

**Configuração:**
- **Tipo:** Gráfico de Área
- **Eixo X:** `D_Calendário[Ano-Mês]`
- **Série 1:** `Total Vendas` (área preenchida)
- **Série 2:** `Vendas Ano Anterior` (linha pontilhada)

**Formatação:**
- Área: Azul com transparência 50%
- Linha ano anterior: Cinza pontilhada
- Preenchimento até zero
- Marcadores nas linhas

**Funcionalidade:**
- Destacar períodos de crescimento/declínio
- Tooltip com diferença % YoY

---

## 🎛️ Filtros e Slicers

### **Slicer 1: Filtro de Ano**
- **Campo:** `D_Calendário[Ano]`
- **Estilo:** Botões horizontais
- **Seleção múltipla:** Sim
- **Formatação:** Botões grandes, azul quando selecionado

### **Slicer 2: Filtro de Produto**
- **Campo:** `D_Produtos[Produto]`
- **Estilo:** Dropdown (economiza espaço)
- **Seleção múltipla:** Sim
- **Ícone:** Lupa para pesquisa

### **Slicer 3: Filtro de País**
- **Campo:** `F_Vendas[Country]`
- **Estilo:** Lista vertical com checkboxes
- **Seleção múltipla:** Sim
- **Pesquisa:** Ativada

### **Slicer 4: Filtro de Segmento**
- **Campo:** `F_Vendas[Segment]`
- **Estilo:** Botões verticais
- **Seleção múltipla:** Sim

### **Botão: Limpar Todos os Filtros**
- **Ação:** Limpar filtros de todos os slicers
- **Estilo:** Botão vermelho com ícone de "X"
- **Posição:** Próximo aos slicers

---

## 🎨 Paleta de Cores Sugerida

### **Cores Principais:**
```
Azul Primário:    #0078D4
Verde Sucesso:    #107C10
Laranja Alerta:   #CA5010
Vermelho Erro:    #D13438
Roxo Destaque:    #5C2D91
Amarelo Info:     #FFB900
```

### **Cores Secundárias:**
```
Cinza Escuro:     #323130
Cinza Médio:      #605E5C
Cinza Claro:      #F3F2F1
Branco:           #FFFFFF
```

### **Gradientes:**
- **Vendas:** Branco → Azul (#0078D4)
- **Lucro:** Branco → Verde (#107C10)
- **Margem:** Vermelho (#D13438) → Amarelo (#FFB900) → Verde (#107C10)

---

## 📱 Versão Mobile (Opcional)

### **Layout Mobile:**
```
┌─────────────────────┐
│  DASHBOARD MOBILE   │
├─────────────────────┤
│  [Filtros ▼]        │
├─────────────────────┤
│  💰 Total Vendas    │
│  R$ X.XXX.XX        │
│  ↑ +X.X% YoY        │
├─────────────────────┤
│  📈 Vendas/Mês      │
│  [Gráfico Linha]    │
├─────────────────────┤
│  📊 Top 3 Produtos  │
│  [Mini Barras]      │
├─────────────────────┤
│  🌍 Top 3 Países    │
│  [Mini Barras]      │
└─────────────────────┘
```

**Dicas Mobile:**
- Usar apenas KPIs principais
- Gráficos simplificados
- Scroll vertical
- Filtros em dropdown/collapse

---

## 🎯 Tooltips Personalizados

### **Tooltip para Produtos:**
Criar página de tooltip separada com:
- Nome do Produto (grande)
- Total de Vendas
- Total de Lucro
- Margem de Lucro %
- Unidades Vendidas
- Mini gráfico sparkline de vendas nos últimos 12 meses

**Configuração:**
1. Criar nova página de relatório
2. Marcar como "Tooltip" nas propriedades
3. Adicionar visuais compactos
4. Aplicar o tooltip nos gráficos principais

---

## 📊 Dashboard de Detalhamento (Drill-Through)

### **Página de Detalhes do Produto:**
Criar página drill-through com:
- Filtro automático por produto
- Tabela detalhada de transações
- Gráfico de vendas por mês
- Análise de margem
- Distribuição geográfica
- Botão "Voltar"

**Campos para Drill-Through:**
- `D_Produtos[Produto]`

---

## 🧪 Exemplo de Medidas para Formatação Condicional

### **Ícones de Tendência:**
```dax
Ícone Crescimento = 
VAR Crescimento = [Crescimento YoY %]
RETURN
    SWITCH(
        TRUE(),
        Crescimento > 10, "▲▲",
        Crescimento > 0, "▲",
        Crescimento > -10, "▼",
        "▼▼"
    )
```

### **Cores Dinâmicas:**
```dax
Cor Margem = 
VAR Margem = [Margem de Lucro %]
RETURN
    SWITCH(
        TRUE(),
        Margem >= 40, "#107C10",  // Verde
        Margem >= 25, "#FFB900",  // Amarelo
        "#D13438"                 // Vermelho
    )
```

---

## ✅ Checklist de Visualizações

### Página 1: Overview
- [ ] 4 Cards KPI no topo
- [ ] Gráfico de linha temporal
- [ ] Gráfico de barras por produto
- [ ] Mapa ou gráfico por país
- [ ] Slicers de filtro
- [ ] Logo e título

### Página 2: Análise de Produtos
- [ ] Matriz produto × país
- [ ] Gráfico de rosca (descontos)
- [ ] Tabela Top 5
- [ ] Gráfico de margem por produto
- [ ] Drill-through configurado

### Página 3: Análise Temporal
- [ ] Gráfico de área (atual vs anterior)
- [ ] Gráfico de cascata (lucro)
- [ ] Tabela de comparação YoY
- [ ] Calendário heat map
- [ ] Slicers de período

### Configurações Gerais
- [ ] Tema aplicado
- [ ] Cores consistentes
- [ ] Fontes legíveis (min 10pt)
- [ ] Tooltips personalizados
- [ ] Versão mobile (opcional)
- [ ] Bookmarks criados
- [ ] Navegação entre páginas

---

## 🎓 Dicas de Design

### **Boas Práticas:**
1. ✅ Limite de 5-7 visuais por página
2. ✅ Alinhar elementos em grid
3. ✅ Usar espaço em branco
4. ✅ Hierarquia visual clara (KPIs no topo)
5. ✅ Cores consistentes com significado
6. ✅ Fontes legíveis (Segoe UI, Arial)
7. ✅ Títulos descritivos

### **Evitar:**
1. ❌ Gráficos 3D (distorcem dados)
2. ❌ Excesso de cores
3. ❌ Textos muito pequenos
4. ❌ Animações excessivas
5. ❌ Gradientes em excesso
6. ❌ Informação irrelevante

---

## 📸 Exportar Imagens para GitHub

### **Screenshots necessários:**
1. `dashboard_overview.png` - Página principal
2. `star_schema.png` - Modelo de dados
3. `dashboard_produtos.png` - Análise de produtos
4. `dashboard_temporal.png` - Análise temporal

### **Como capturar:**
1. Power BI Desktop → Arquivo → Exportar → Imagem
2. Resolução: 1920x1080 (Full HD)
3. Formato: PNG (melhor qualidade)

---

**🎨 Com essas visualizações, você terá um dashboard profissional e completo!**

