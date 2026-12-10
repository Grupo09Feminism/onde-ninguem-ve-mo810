# Onde Ninguém Vê: Desigualdades e Hierarquias no Clima Escolar

Projeto final da disciplina **MO810 - Feminismo de Dados** (Instituto de Computação, UNICAMP, 2026).

* **Autoria:** Allison Serra, Diogo Carvalho e Ines Huamán
* **Orientação:** Profa. Dra. Sandra Avila

## Conteúdo do repositório
* [`1_preprocessamento.ipynb`](1_preprocessamento.ipynb): auditoria da planilha original (197 variáveis e 413 estudantes), verificação de rastreabilidade do dicionário, tratamento de dados ausentes (`.`) e padronização de escalas.
* [`2_analiseInterseccional.ipynb`](2_analiseInterseccional.ipynb): análise estatística e visualizações interseccionais (sobreposição de papéis no bullying, assimetrias entre meninas e meninos, recorte por raça/cor e percurso escolar).
* [`Diccionario_preguntas_Tabela.xlsx`](Diccionario_preguntas_Tabela.xlsx): dicionário de variáveis reconstruído para as 197 colunas da base.

## Governança e ética de dados
Em conformidade com a **LGPD** e a licença **CC BY-NC 4.0** do repositório REDU/UNICAMP, os registros individuais dos estudantes não são redistribuídos aqui. Para reproduzir a execução:
1. Baixe a planilha `Tabela_Escolares_adolescentes_2019.xlsx` diretamente na fonte oficial: https://doi.org/10.25824/REDU/4SRLIE
2. Execute o caderno `1_preprocessamento.ipynb` para gerar a base limpa localmente e, em seguida, execute `2_analiseInterseccional.ipynb`.
