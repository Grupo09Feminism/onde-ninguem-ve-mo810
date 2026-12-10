# Onde Ninguém Vê

Projeto final de **MO810 - Feminismo de Dados** (Instituto de Computação, UNICAMP, 2026).

* **Autoria:** Allison Reynoso, Ines Huamán e Diogo Carvalho
* **Docente:** Profa. Dra. Sandra Avila

---

## O que queremos responder?

O bullying escolar revela hierarquias de poder? Quem ocupa o lugar de quem sofre, quem agride e quem é protegido, e o que a escola faz diante disso?

Nossa hipótese é que o bullying funciona como um mecanismo para marcar quem está no comando e quem não está dentro do espaço escolar.

---

## De onde vêm os dados?

Usamos a base pública depositada no **REDU/UNICAMP** (`doi:10.25824/REDU/4SRLIE`), coletada em 2019 com **413 estudantes** (10 a 19 anos, do 6º ano do Fundamental ao 3º ano do Ensino Médio) de uma escola pública de Campinas.

A planilha tem **197 variáveis** divididas em:
* **Identificação:** ID, idade, sexo, raça/cor, série, turma e período.
* **Escalas subjetivas (1 a 10):** popularidade, realização e autoestima.
* **Saúde e conduta:** bullying, cutting (autolesão), PHQ-9 (depressão), Grit-S e SRQ-20.
* **Clima escolar (104 perguntas):** relações sociais, regras e sanções, intimidação, família e infraestrutura.

**O que a base não mostra:** quem faltou no dia da aplicação (por saúde mental, por medo do bullying ou por falta de autorização legal) ficou de fora dos números. Além disso, a base original não veio com dicionário de variáveis, então reconstruímos o mapeamento das 197 colunas em `Diccionario_preguntas_Tabela.xlsx`.

---

## O que encontramos?

<p align="center">
  <img src="figuras/venn_papeis_bullying.png" alt="Combinações de papéis no bullying" width="580">
</p>

1. **A escola muitas vezes não freia o problema:** apenas 35% dos estudantes dizem conseguir contar muitas vezes ou sempre com os adultos para resolver conflitos.
2. **Os papéis se misturam:** só 14,9% (60 pessoas) não estiveram envolvidos nos últimos 3 meses. A maior fatia — **36,5% (147 estudantes)** — aparece ao mesmo tempo como alvo, autor e testemunha.
3. **Quem só sofre fica por baixo:** quem é apenas alvo e não agride tem a menor média de popularidade (4,0) e de satisfação com a vida (5,9).
4. **Meninas e meninos vivem o problema de jeitos diferentes:** meninos relatam mais ter agredido ou provocado colegas, mas meninas concentram muito mais ideação suicida (52,8% vs. 22,9%), autolesão (38,3% vs. 14,8%) e sintomas graves de depressão no PHQ-9 (32,2% vs. 12,3%).
5. **Raça e gênero pesam juntos:** entre meninas negras, 85,0% se reconhecem alvo de bullying e 57,1% relatam autolesão. Já a reprovação escolar aparece mais entre meninos negros (31,0%) e pardos (25,0%).
6. **O cenário muda ao longo da escola:** a vitimização direta atinge o pico no 8º ano (82%), enquanto no Ensino Médio caem a autoestima e a satisfação com a vida das meninas (mediana 5 de 10) e sobem a ideação suicida (53,1%) e o cyberbullying (69,2%).

---

## Arquivos deste repositório

* [`1_preprocessamento.ipynb`](1_preprocessamento.ipynb): auditoria das 197 colunas, verificação de células vazias e marcações `.`, padronização de escalas e criação das variáveis de análise.
* [`2_analiseInterseccional.ipynb`](2_analiseInterseccional.ipynb): cruzamentos e gráficos usados na apresentação (sobreposição de papéis, gênero, raça/cor e percurso escolar).
* [`Diccionario_preguntas_Tabela.xlsx`](Diccionario_preguntas_Tabela.xlsx): dicionário reconstruído das variáveis da base.
* `figuras/`: imagens exportadas das análises.

---

## Privacidade (LGPD) e como rodar

Para proteger a identidade dos adolescentes (LGPD) e respeitar a licença **CC BY-NC 4.0** do REDU/UNICAMP, não subimos a planilha original nem arquivos com respostas individuais aqui.

Se quiser reproduzir os cadernos:
1. Baixe `Tabela_Escolares_adolescentes_2019.xlsx` direto no REDU/UNICAMP: `https://doi.org/10.25824/REDU/4SRLIE`
2. Rode primeiro `1_preprocessamento.ipynb` para gerar a base limpa no seu ambiente.
3. Rode em seguida `2_analiseInterseccional.ipynb`.
