# FinanceSmart – Scripts SQL do Mini-mundo de Controle Financeiro Pessoal

Este repositório contém os scripts SQL utilizados no projeto acadêmico de modelagem e implementação
de um sistema de **Controle Financeiro Pessoal (FinanceSmart)**.

## 🧱 Tecnologias

- Banco de Dados: MySQL
- Ferramenta: MySQL Workbench
- Linguagem: SQL (DDL e DML)

## 📂 Estrutura

- `sql/01_create_schema.sql`  
  Criação do banco de dados `financesmart` e das tabelas (modelo lógico).

- `sql/02_insert_dados.sql`  
  Comandos `INSERT` para povoar as tabelas principais com dados de exemplo.

- `sql/03_select_consultas.sql`  
  Consultas `SELECT` usando `WHERE`, `ORDER BY`, `LIMIT`, `JOIN` e `GROUP BY`.

- `sql/04_update_delete.sql`  
  Comandos `UPDATE` e `DELETE` com condições, respeitando integridade referencial.

## ▶️ Como executar

1. Criar o banco e as tabelas:

   ```sql
   SOURCE sql/01_create_schema.sql;
