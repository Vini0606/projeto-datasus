# Produção ambulatorial do SUS (DataSUS-SIA)

Em 4,9 milhões de registros do SIA/SUS, de janeiro de 2024 a janeiro de 2026, **84% das combinações de município, subgrupo de procedimento e mês não têm produção**. O valor médio por procedimento também varia ao longo do ano: sobe no segundo semestre e cai em janeiro, nos dois anos analisados.

**Dashboard:** [projeto-datasus.streamlit.app](https://projeto-datasus.streamlit.app/)

## O que o projeto faz

1. **Coleta.** Um robô em Playwright baixa do Tabnet os 50 arquivos de quantidade e de valor aprovado, um par por mês, em menos de 10 minutos. À mão, a mesma coleta leva cerca de 2 horas (estimativa).
2. **Carga.** Os arquivos são normalizados e gravados em PostgreSQL, na tabela `producao_ambulatorial`. As linhas sem produção, que o Tabnet omite ou marca com hífen, entram como zero.
3. **Qualidade.** Auditoria de completude e consistência, com diagrama de Pareto e matriz GUT para priorizar os problemas.
4. **Análise.** Análises univariada e bivariada e segmentação dos municípios em três grupos com K-Means.
5. **Dashboard.** Painel em Streamlit com os dados e as estatísticas descritivas.

## Principais achados

| Achado | Número | Onde está |
| --- | --- | --- |
| Tamanho da base | 4.878.560 registros, com 100% de completude em todos os campos | `notebooks/01_qualidade_e_limpeza.ipynb` |
| Registros sem produção | 4.096.598 com valor aprovado igual a zero (84%) | `notebooks/01_qualidade_e_limpeza.ipynb` |
| Concentração | Assimetria de 57 e coeficiente de variação de 1.617% no valor aprovado | `notebooks/02_analise_univariada.ipynb` |
| Quantidade e valor | Correlação de Spearman de 0,88 e de Pearson de 0,53: o volume ordena bem o valor, mas a relação não é linear, porque cada tipo de procedimento tem seu preço | `notebooks/03_analise_bivariada.ipynb` |
| Sazonalidade | O valor médio por procedimento chega a cerca de R$ 10 entre julho e outubro e cai em janeiro (R$ 7,80 em janeiro de 2025) | `notebooks/03_analise_bivariada.ipynb` |

## Pendências conhecidas

- São Paulo não aparece entre os municípios de maior produção. A cobertura da coleta precisa ser conferida antes de usar totais ou rankings de municípios.
- O rótulo "Município" foi carregado como se fosse um subgrupo de procedimento.
- A auditoria apontou risco de duplicidade de carga, ainda não medido.
- Os notebooks de séries temporais e de modelos lineares ainda não foram desenvolvidos.
- O arquivo `database/schema.sql` e o `Makefile` estão vazios: a tabela é criada pelo próprio carregador, com SQLAlchemy.

## Como rodar

A partir da raiz do projeto:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux e macOS: source .venv/bin/activate
pip install -e .
playwright install

# crie um arquivo .env com a conexão do PostgreSQL:
# DB_URL=postgresql://usuario:senha@localhost:5432/datasus

python src/crawler/scraper.py          # baixa os arquivos para data/raw
python src/database_loader/loader.py   # carrega os arquivos no PostgreSQL
streamlit run src/dashboard/app.py     # abre o dashboard
```

## Estrutura

```
docs/reports/     relatório em LaTeX
notebooks/        qualidade, análise univariada, bivariada e multivariada
src/crawler/      coleta no Tabnet com Playwright
src/database_loader/  carga no PostgreSQL
src/analysis/     módulos de análise usados pelos notebooks
src/dashboard/    painel em Streamlit
```

## Dados

Os dados vêm do [DataSUS](http://datasus.saude.gov.br/), pelo Tabnet do Sistema de Informações Ambulatoriais (SIA/SUS). Eles não ficam no repositório: a coleta os baixa para `data/raw`.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
