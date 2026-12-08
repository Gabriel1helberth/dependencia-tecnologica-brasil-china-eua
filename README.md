# Dependência tecnológica brasileira: relações comerciais com a China e os Estados Unidos

Repositório de reprodução do artigo **"Dependência tecnológica brasileira: uma análise das relações comerciais com a China e os Estados Unidos"**, de Gabriel Helberth de Oliveira Melo Souza, apresentado à disciplina de Modelagem e Programação Estatística do curso de Ciência da Computação do Instituto Brasileiro de Ensino, Desenvolvimento e Pesquisa (IDP), Brasília, 2026. Orientador do curso: Felipe da Cruz Dias.

## Sobre o estudo

O artigo examina indícios de dependência tecnológica do Brasil nas relações comerciais com China e Estados Unidos, com ênfase na indústria eletroeletrônica. A abordagem é quantitativa descritiva e documental, com séries de comércio exterior de 2018 a 2025, importações de produtos tecnológicos, dados bilaterais e indicadores complementares de mercado de TI, emprego e inovação.

**Questão de pesquisa:** em que medida a composição e a evolução das importações brasileiras de produtos tecnológicos provenientes da China e dos Estados Unidos revelam indícios de dependência tecnológica, e quais podem ser suas implicações econômicas?

Principais resultados, detalhados no artigo:

- déficit comercial eletroeletrônico em todos os anos de 2018 a 2025, concentrado em componentes elétricos e eletrônicos;
- déficit crescente em termos nominais, de cerca de US$ 2,4 bilhões por ano, sem deterioração proporcional da cobertura das importações pelas exportações;
- participação expressiva da China nas importações do setor, embora o Brasil tenha superávit no comércio total de bens com ela;
- testes estatísticos usados apenas de forma exploratória, por causa do número pequeno de anos e da dependência temporal das séries.

As evidências comerciais não medem, sozinhas, a capacidade produtiva nacional nem estabelecem causalidade.

## Estrutura do repositório

```
dependencia-tecnologica-brasil/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── artigo/
│   └── dependencia_tecnologica_brasileira.pdf   # versão do artigo (30 páginas)
├── dados/
│   ├── dados_artigo.zip                          # os 10 arquivos de dados usados no artigo
│   └── README.md                                 # descrição dos arquivos do ZIP
├── notebooks/
│   └── analise_estatistica_dados_artigo.ipynb    # gera todos os números, tabelas e figuras
├── figuras/                                      # figuras 01, 02, 05, 13, 14, 16 e 18 do artigo
└── resultados_analise/                           # tabelas (CSV) e figuras gerados pelo notebook
```

## Como reproduzir

1. Instale o Python 3.10 ou superior e as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Execute o notebook a partir da pasta `notebooks/`:

   ```bash
   cd notebooks
   jupyter lab analise_estatistica_dados_artigo.ipynb
   ```

   Rode as células em ordem. O notebook segue a sequência das seções do artigo.

3. As tabelas e figuras são gravadas em `resultados_analise/`, na raiz do repositório.

O notebook lê o `dados/dados_artigo.zip` diretamente, sem extraí-lo. Se o ZIP estiver em outro local, preencha `ZIP_MANUAL` na segunda célula de código.

Pontos de reprodutibilidade:

- os valores originais estão em dólares correntes (FOB); a conversão para reais usa a taxa única de **R$ 5,5849 por US$**, média de 2025 das cotações PTAX de fechamento do Banco Central do Brasil;
- os testes exatos de permutação (Spearman com oito anos) são determinísticos; o de Spearman com a série da China (onze anos) usa 200.000 reamostragens com semente fixa (`20261114`);
- as parcelas da ABES/IDC e os vínculos e investimentos da Brasscom não estão no ZIP: são digitados no notebook como tabelas fixas, com a fonte indicada;
- a edição de cada fonte deve ser reconferida em caso de atualização, especialmente o total de importações de 2025 e as versões do relatório setorial da Brasscom.

O notebook foi executado neste repositório com Python 3.13, pandas 3.0, NumPy 2.5, SciPy 1.18 e Matplotlib 3.11, sem erros.

## Correspondência entre notebook e artigo

| Seção do notebook | Seção do artigo |
|---|---|
| 1. Ambiente e leitura do ZIP | Metodologia: delineamento, fontes e organização documental |
| 2. Caracterização da base e integridade dos registros | Resultados: caracterização da base |
| 3. Indicadores e conversão para reais | Metodologia: indicadores e conversão |
| 4. Evolução do comércio eletroeletrônico, 2018–2025 | Resultados |
| 5. Composição por área, 2025 | Resultados |
| 6. Importações de produtos selecionados, 2020–2025 | Resultados |
| 7. Relações bilaterais com China e Estados Unidos | Resultados |
| 8. Estatísticas e testes exploratórios | Resultados |
| 9. Indicadores internacionais e contextuais | Resultados |
| 10. Mercado de TI e macrossetor de TIC | Resultados |
| 11. Inovação e emprego formal | Resultados |
| 12. Divergências documentais | Resultados |
| 13. Síntese: valores em dólares e em reais | Discussão |
| 14. Conferências | Apêndice |
| 15. Fontes dos dados | Fontes dos dados |

## Dados

O `dados/dados_artigo.zip` reúne dez arquivos CSV: a base consolidada (1.078 registros, 29 fontes catalogadas), a série mensal de emprego, o catálogo de fontes e os arquivos de auditoria, evidências, projeções e indicadores derivados. A descrição de cada arquivo está em [`dados/README.md`](dados/README.md).

Os dados vêm de publicações de terceiros (Abinee/Decon, SECEX/MDIC, CAGED/MTE, ABES/IDC, Brasscom, IBGE, OCDE, Banco Mundial, CNI, entre outras). O consolidado apenas os reúne: para citar um valor, cite a **fonte original**, identificada pelo `fonte_id` e descrita em `catalogo_fontes.csv`, e não o arquivo. Os direitos sobre os dados permanecem com as instituições que os produziram.

## Como citar

Veja o arquivo [`CITATION.cff`](CITATION.cff):

> SOUZA, Gabriel Helberth de Oliveira Melo. *Dependência tecnológica brasileira: uma análise das relações comerciais com a China e os Estados Unidos*. Brasília: IDP, 2026. Trabalho da disciplina de Modelagem e Programação Estatística.

## Licença

Este repositório usa a licença [MIT](LICENSE) (© 2026 Gabriel Helberth de Oliveira Melo Souza), que cobre o código, o notebook, o texto do artigo e os materiais produzidos pelo autor.

A licença **não se estende aos dados de terceiros** reunidos em `dados/dados_artigo.zip`: os direitos sobre eles permanecem com as instituições que os publicaram (veja a seção *Dados*).