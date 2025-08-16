# 📊 Projeto: Análise de Vendas pela Internet (AdventureWorksDW)

## 📖 Descrição do Projeto
Este projeto analisa o banco de dados **Vendas_Internet (AdventureWorksDW)** utilizando **SQL Server** para extração e modelagem dos dados, integrado ao **Excel** para visualização final em dashboards interativos.  

O objetivo foi **responder perguntas de negócio reais** e apresentar insights estratégicos sobre as vendas online no ano de **2013**.

---

## 🛠️ Tecnologias Utilizadas
- **SQL Server** → Criação de views e consultas analíticas  
- **Excel (Power Query + Dashboards)** → Integração com banco e visualização dos dados  
- **GitHub** → Documentação e compartilhamento do projeto  

---

## 🔎 Estrutura da Análise
1. **Extração de dados no SQL Server**  
   - Criação da view `VENDAS_INTERNET` consolidando fatos e dimensões.  
   - Consultas para:  
     - Receita total por mês em 2013  
     - Vendas por categoria de produto  

2. **Integração SQL Server ↔ Excel**  
   - Conexão via ODBC/Power Query para atualização dinâmica.  

3. **Visualização e Dashboard**  
   - KPIs principais (Receita, Quantidade Vendida, Ticket Médio).  
   - Gráficos de Receita por Categoria.  
   - Receita Mensal ao longo de 2013 (sazonalidade).  
   - Segmentação por País e Sexo do Cliente.  

---

## 📂 Estrutura do Repositório
📦 Projeto_Vendas_Internet
┣ 📜 README.md
┣ 📂 SQL
┃ ┗ 📜 VENDAS_INTERNET.sql
┣ 📂 Excel
┃ ┗ 📊 Dashboard_Vendas_Internet.xlsx
┣ 📂 Imagens
┃ ┣ 📸 sql_view.png
┃ ┣ 📸 dashboard_resumo.png
┃ ┣ 📸 dashboard_receita_categoria.png
┃ ┗ 📸 dashboard_receita_mes.png

---

## 📸 Imagens do Projeto

### 🔹 View criada no SQL Server
<img width="1097" height="835" alt="image" src="https://github.com/user-attachments/assets/6ed5c44b-5e3e-42db-baac-ffb19607f673" />


---

### 🔹 Dashboard Resumo no Excel
<img width="1367" height="659" alt="image" src="https://github.com/user-attachments/assets/8ba6dcf3-f3e3-441d-97b3-c7bfce37f381" />


---

### 🔹 Receita por Categoria
<img width="347" height="223" alt="image" src="https://github.com/user-attachments/assets/01ae7e15-22db-4bcf-97f8-42f524efa8c0" />

---

### 🔹 Receita Mensal em 2013
<img width="478" height="547" alt="image" src="https://github.com/user-attachments/assets/926b291b-4fdf-4702-b432-934c2d2560ed" />


---

## 🎯 Principais Insights
- **Categorias mais lucrativas**: destaque para os produtos da categoria *X*.  
- **Sazonalidade**: maior volume de vendas no período *Y*.  
- **Perfil dos clientes**: concentração em *países A e B*, com predominância do gênero *Z*.  

---

## 🚀 Aprendizados
- Aplicação de **joins complexos e views** no SQL Server.  
- Integração prática de **banco de dados relacional com Excel**.  
- Criação de dashboards dinâmicos focados em **decisão de negócio**.  

---

## 👩‍💻 Autora
**Luiza Lisboa**  
