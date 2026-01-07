# 📊 Dashboard de Assinaturas – Exercício de Aula

## Visão Geral do Projeto
Este projeto apresenta um dashboard interativo desenvolvido em Excel para análise de assinaturas do Xbox One, utilizando dados fictícios com foco em métricas relevantes para o negócio. O painel foi criado com base em boas práticas de organização e visualização, sendo útil para profissionais que desejam acompanhar indicadores de desempenho, entender o comportamento dos assinantes e tomar decisões estratégicas com base em dados. Ele responde a perguntas-chave como volume de novas assinaturas, taxa de renovação automática e preferências de plano, oferecendo uma visão clara e dinâmica da evolução da base de clientes.

---

## 🎯 Objetivo do Negócio

**Aumentar a base de assinantes.**

A partir desse objetivo, foram definidas perguntas de negócio que orientaram a construção das métricas e visualizações:

- Estamos trazendo novas assinaturas? *(Start Date)*
- Qual é o percentual de assinaturas renováveis automaticamente?
- Qual é o tipo de assinatura preferida?
- Qual tipo de assinatura traz mais renovações automáticas?

Essas perguntas guiaram a criação das tabelas dinâmicas, fórmulas e gráficos presentes no dashboard.

---

## 🗂 Estrutura do Arquivo

O arquivo **`dashboardExercício.xlsx`** foi organizado em abas específicas, seguindo boas práticas de separação entre dados, cálculos e visualização:
```
dashboardExercício.xlsx
├── assets/        # Logos, imagens e paleta de cores
├── bases/         # Base de dados fictícia
├── cálculos/      # Tabelas dinâmicas e fórmulas
└── dashboard/     # Painel final

```


> As abas `Assets`, `Cálculos` e `Bases` ficam **ocultas**, garantindo que o usuário final visualize apenas o painel.

![Abas](./Imagens/abas.jpg)

### **4. `dashboard`**  
A aba principal e visível do arquivo.  
Aqui estão as métricas, gráficos e segmentações que compõem o painel final.

---

## 📈 Construção das Métricas

### ✔ Novas Assinaturas (Start Date)
Criada com uma tabela dinâmica:
- **Linhas:** Meses (Start Date)  
- **Valores:** Contagem de Start Date  

### ✔ Percentual de Assinaturas Renováveis
Baseado na contagem de registros com *Auto Renewal = Yes*.

### ✔ Tipo de Assinatura Preferida
Obtido com a fórmula:

```excel
=ÍNDICE(B30:B32;CORRESP(MÁXIMO(E30:E32);E30:E32;0);1)
```

Aplicada sobre uma tabela dinâmica com:
- **Colunas:** Auto Renewal  
- **Linhas:** Subscription Type  
- **Valores:** Subscription Type Auto Renewal  

### ✔ Tipo de Assinatura Mais Renovada
Identificado a partir da mesma tabela dinâmica, analisando os valores de *Auto Renewal = Yes*.

---

## 📊 Visualizações do Dashboard

O painel final apresenta:

![Dashboard Completo](./Imagens/dashboard2.jpg)

### 🟦 **Segmentação por Mês**
Permite filtrar todas as métricas e gráficos dinamicamente.

![Dashboard Filtrado](./Imagens/dashboard3.jpg)

### 🟩 **Cartões de Indicadores**
- Total de assinaturas  
- % de assinaturas com renovação automática  
- Assinatura mais escolhida  
- Assinatura mais renovada  

![Cartões KPI](./Imagens/cartoes.jpg)

### 📊 **Gráfico de Barras Empilhadas**
Mostra, para cada tipo de assinatura (Monthly, Quarterly, Annual):
- Quantas são renováveis  
- Quantas não são  

### 🥧 **Gráficos de Pizza**
1. **Assinaturas x Plano**  
   Distribuição percentual entre os tipos de assinatura.

2. **Assinaturas com Renovação**  
   Percentual total de assinaturas renováveis vs. não renováveis.

---

## 🚀 Resultado Final

O resultado é um **dashboard fluido, interativo e orientado a métricas**, capaz de responder rapidamente às principais perguntas de negócio relacionadas ao crescimento da base de assinantes.

Ele demonstra:
- Organização profissional do arquivo  
- Uso eficiente de tabelas dinâmicas  
- Aplicação de fórmulas avançadas  
- Construção de KPIs relevantes  
- Visualização clara e objetiva para tomada de decisão  

---

# 🛠️ **Tecnologias e Recursos Utilizados**

Este projeto foi desenvolvido utilizando recursos avançados do Excel, incluindo:

- **Microsoft Excel**
- **Tabelas Dinâmicas** para sumarização e análise dos dados
- **Segmentações de Dados** para filtros interativos
- **Fórmulas avançadas**, como:
  - `ÍNDICE`
  - `CORRESP`
  - `MÁXIMO`
  - `INFODADOSTABELADINÂMICA` (GETPIVOTDATA)
- **Visualizações**, incluindo:
  - Gráficos de barras empilhadas
  - Gráficos de pizza
  - Cartões de KPI
- **Boas práticas de organização**, com separação entre dados, cálculos e visualização

---

# 📚 **Aprendizados**

Durante o desenvolvimento deste dashboard, alguns aprendizados importantes foram consolidados:

- A importância de **organizar o arquivo em abas temáticas**, separando dados, cálculos e visualização.
- Como **estruturar KPIs orientados a perguntas de negócio**, garantindo que cada métrica responda a uma necessidade real.
- O valor de **tabelas dinâmicas bem configuradas** para análises rápidas e flexíveis.
- Como **fórmulas avançadas** podem complementar tabelas dinâmicas e enriquecer o painel.
- A relevância de criar dashboards **focados em tomada de decisão**, com clareza visual e fluidez na navegação.
- Como **segmentações** tornam o dashboard mais interativo e intuitivo para o usuário final.

## 🚀 Próximos Passos / Melhorias Futuras
Algumas evoluções planejadas para versões futuras deste projeto incluem:
- Adicionar análises segmentadas por região, país ou perfil de usuário.
- Criar uma versão em Power BI com automação e visualizações mais avançadas.
- Automatizar a atualização da base via Power Query.
- Incluir novos KPIs estratégicos, como:
- LTV (Lifetime Value)
- Churn Rate
- CAC (Custo de Aquisição de Cliente)
- Criar um painel adicional com tendências históricas e previsões.
- Adicionar um guia de uso em PDF para usuários finais.


---

## 📂 **Como abrir o arquivo**

Basta baixar o arquivo **`dashboardExercício.xlsx`** e abri‑lo no **Microsoft Excel 2016 ou superior**.  
Não é necessário habilitar macros ou permissões especiais.

---

## 🧩 **Requisitos**

- Microsoft Excel **2016 ou superior**  
- **Macros não são necessárias**  
- Segmentações de dados habilitadas  
- Recomenda-se manter a visualização em **tela cheia** para melhor experiência  

---



### 🪶 Autora

Nayara Almeida

[🔗 LinkedIn](https://www.linkedin.com/in/nayara-falmeida/)

[💻 GitHub](https://github.com/Nayarah)