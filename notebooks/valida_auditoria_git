# Databricks notebook source
df_gold = spark.table("workspace.varejo_lab.vendas_gold_executivo")
receita = df_gold.collect()[0]["receita_total"]

assert receita > 0, "Falha de auditoria: receita zerada!"
print(f"Auditoria Git aprovada! Receita validada: R$ {receita}")
