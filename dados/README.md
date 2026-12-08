# Dados do artigo

`dados_artigo.zip` contém dez arquivos CSV, todos usados no artigo, dentro da pasta `dados_tecnologia_simplificados/`. O notebook lê o ZIP diretamente.

| Arquivo (dentro do ZIP) | Linhas | Conteúdo |
|---|---:|---|
| `01_Dados/dados_tecnologia_consolidado.csv` | 1.078 | Base consolidada: comércio, mercado, indicadores e inovação, com `registro_id`, `dataset_id`, período, país, valor, unidade e `fonte_id` |
| `01_Dados/emprego_eletroeletronico_mensal.csv` | 280 | Emprego mensal da indústria eletroeletrônica (admissões, desligamentos, saldo e estoque) |
| `03_Referencias/catalogo_fontes.csv` | 29 | Catálogo das fontes (F001–F029), com referência abreviada e endereço |
| `04_Auditoria/comparacao_importacoes_panorama_2018_2025.csv` | 72 | Comparação das importações entre as edições F019 e F018 |
| `04_Auditoria/ocorrencias_para_revisao.csv` | 13 | Ocorrências encontradas na auditoria, com gravidade e ação |
| `07_Dados_Documentais/valores_2025_panorama_em_quarentena.csv` | 9 | Valores de 2025 divergentes entre edições, mantidos separados |
| `05_Para_Artigo/evidencias_documentais_para_artigo.csv` | 9 | Evidências documentais e cuidados de uso |
| `06_Cenarios_e_Projecoes/projecoes_e_simulacoes_nao_observadas.csv` | 8 | Projeções e cenários, mantidos fora das observações |
| `09_Indicadores_Derivados/comparativo_bilateral_2024_2025.csv` | 2 | Importações de China e EUA e participações em 2024 e 2025 |
| `09_Indicadores_Derivados/variacao_anual_produtos_2020_2025.csv` | 60 | Importações e variações anuais de dez grupos de produtos, 2020–2025 |

Cuidados de uso:

- os valores monetários originais estão em dólares correntes (FOB); unidades diferentes (dólares, reais, pessoas, percentuais) não devem ser somadas;
- os registros de projeção não são observações;
- o consolidado não é uma amostra aleatória: cada `dataset_id` descreve um fenômeno e um período próprios.
