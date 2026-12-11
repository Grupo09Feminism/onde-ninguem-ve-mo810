<div align="center">

# Onde Ninguém Vê
### Desigualdades e Hierarquias no Clima Escolar

[![UNICAMP](https://img.shields.io/badge/UNICAMP-IC%20%7C%20MO810-7A1C3D?style=for-the-badge)](https://www.ic.unicamp.br/)
[![Book](https://img.shields.io/badge/Baseado%20em-Data%20Feminism-D94E82?style=for-the-badge)](https://data-feminism.mitpress.mit.edu/)
[![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Matplotlib-1B7F8E?style=for-the-badge)](#como-rodar)
[![LGPD](https://img.shields.io/badge/Privacidade-LGPD%20%7C%20Dados%20Agregados-2E7D5B?style=for-the-badge)](#privacidade-lgpd-e-como-rodar)

**Autoria:** Allison Reynoso, Ines Huamán e Diogo Carvalho  
**Docente:** Profa. Dra. Sandra Avila  
Instituto de Computação (IC) · Universidade Estadual de Campinas (UNICAMP) · 2026

</div>

---

## O que queremos responder?

> *O bullying escolar revela hierarquias de poder? Quem ocupa o lugar de quem sofre, quem agride e quem é protegido, e o que a escola faz diante disso?*

Nossa hipótese é que o bullying não é apenas um conflito isolado entre colegas, mas um mecanismo que marca **quem está no comando e quem não está** dentro da escola.

---

## Referências que guiam a análise

Toda a leitura dos dados foi construída a partir do livro ***Data Feminism***, de **Catherine D'Ignazio e Lauren F. Klein** (2020), dialogando com a **matriz de dominação** de **Patricia Hill Collins**:

* **Examinar e desafiar o poder:** olhar quem define as regras na escola e por que 65% dos alunos dizem não conseguir contar sempre com os adultos nos conflitos.
* **Repensar binarismos e hierarquias:** mostrar que os papéis de *alvo*, *autor* e *testemunha* não são caixinhas fechadas, mas posições que se sobrepõem.
* **Considerar o contexto:** auditar quem ficou de fora da coleta (quem faltou por saúde mental, medo ou falta de autorização) e reconstruir o dicionário das 197 variáveis que não veio com a base.
* **Tornar o trabalho visível:** documentar cada passo de limpeza e cruzamento para que qualquer pessoa possa auditar o processo sem expor os adolescentes.

---

## De onde vêm os dados?

Usamos a base pública depositada no **REDU/UNICAMP** (`doi:10.25824/REDU/4SRLIE`), coletada em 2019 em uma escola pública de Campinas com **413 estudantes** (10 a 19 anos, do 6º ano do Fundamental ao 3º ano do Ensino Médio) e **197 variáveis**:

| Bloco da planilha | O que contém | Quantidade |
| :--- | :--- | :---: |
| **Identificação** | ID, idade, sexo, raça/cor, série, turma e período | 7 colunas |
| **Escalas subjetivas (1 a 10)** | Popularidade, realização/satisfação com a vida e autoestima | 3 colunas |
| **Saúde e conduta** | Bullying, cutting (autolesão), PHQ-9 (depressão), Grit-S e SRQ-20 | 21 colunas |
| **Clima escolar** | Relações sociais, regras e sanções, intimidação, família e infraestrutura | 104 colunas |
| **Outras** | Nível socioeconômico, escores calculados e colunas sem documentação | 62 colunas |

---

## O que encontramos?

<p align="center">
  <img src="figuras/venn_papeis_bullying.png" alt="Combinações de papéis no bullying" width="560">
</p>

* **Os papéis se misturam:** só 14,9% (60 pessoas) não estiveram envolvidos nos últimos 3 meses. A maior fatia — **36,5% (147 estudantes)** — aparece ao mesmo tempo como alvo, autor e testemunha[cite: 2, 23].
* **Quem só sofre fica por baixo:** quem é apenas alvo e não agride tem a menor média de popularidade (4,0) e de satisfação com a vida (5,9)[cite: 24].
* **Meninas e meninos vivem o problema de jeitos diferentes:** meninos relatam mais ter agredido ou provocado colegas, mas meninas concentram muito mais ideação suicida (52,8% vs. 22,9%), autolesão (38,3% vs. 14,8%) e sintomas graves de depressão no PHQ-9 (32,2% vs. 12,3%)[cite: 25, 26].
* **Raça e gênero pesam juntos:** entre meninas negras, 85,0% se reconhecem alvo de bullying e 57,1% relatam autolesão. Já a reprovação escolar aparece mais entre meninos negros (31,0%) e pardos (25,0%)[cite: 27].
* **O cenário muda ao longo da escola:** a vitimização direta atinge o pico no 8º ano (82%), enquanto no Ensino Médio caem a autoestima e a satisfação com a vida das meninas (mediana 5 de 10) e sobem a ideação suicida (53,1%) e o cyberbullying (69,2%)[cite: 28, 29].

---

## Estrutura do repositório

O repositório está organizado em duas etapas sequenciais, primeiro a auditoria e limpeza, depois os cruzamentos interseccionais — acompanhadas do dicionário reconstruído e das figuras da apresentação:

```text
onde-ninguem-ve-mo810/
│
├── 1_preprocessamento.ipynb           #Etapa 1: auditoria das 197 colunas, dados ausentes ('.') e limpeza
├── 2_analiseInterseccional.ipynb      #Etapa 2: testes e gráficos (Venn, dumbbell, heatmaps)
├── Diccionario_preguntas_Tabela.xlsx  #Dicionário de variáveis reconstruído para as 197 colunas
│
├── figuras/                           #Imagens exportadas usadas no relatório e neste README
│   └── venn_papeis_bullying.png
│
└── README.md                          #Documentação geral do projeto
└── Anexo https://htmlpreview.github.io/?https://github.com/Grupo09Feminism/onde-ninguem-ve-mo810/blob/main/painel_simples%20(8).html
