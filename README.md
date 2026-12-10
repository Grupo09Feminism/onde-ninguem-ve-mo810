# Onde Ninguém Vê: Desigualdades e Hierarquias no Clima Escolar

![UNICAMP](https://img.shields.io/badge/UNICAMP-IC%20%7C%20MO810-7A1C3D?style=flat-square)
![Tema](https://img.shields.io/badge/Feminismo%20de%20Dados-Interseccionalidade-D94E82?style=flat-square)
![Privacidade](https://img.shields.io/badge/Governan%C3%A7a-LGPD%20%7C%20Dados%20Agregados-2E7D5B?style=flat-square)

Repositório de auditoria, reprodutibilidade e análise interseccional do projeto **Onde Ninguém Vê**, desenvolvido na disciplina **MO810 - Feminismo de Dados** do Instituto de Computação da Universidade Estadual de Campinas (UNICAMP, 2026).

* **Autoria:** Allison Serra, Diogo Carvalho e Ines Huamán
* **Docente:** Profa. Dra. Sandra Avila

---

## Contexto e Motivação

As estatísticas escolares costumam tratar o bullying como um fenômeno homogêneo, reduzido a papéis fixos de agressor e vítima. Sob a perspectiva do **Feminismo de Dados** (D'Ignazio e Klein) e da **matriz de dominação** (Patricia Hill Collins), investigamos 413 respostas de estudantes do Ensino Fundamental II e Ensino Médio (base pública REDU/UNICAMP, 197 variáveis) para responder a três perguntas:

1. Como os papéis de **alvo, autor e testemunha** se sobrepõem no cotidiano escolar?
2. De que maneira as vivências de violência e sofrimento psíquico se distribuem de forma desigual entre **meninas e meninos**?
3. Como os marcadores de **gênero, raça/cor e etapa escolar** se articulam na produção de hierarquias e vulnerabilidades?

---

## Principais Achados

<p align="center">
  <img src="figuras/venn_papeis_bullying.png" alt="Combinações de papéis no bullying" width="620">
</p>

* **Sobreposição de papéis:** Apenas 14,9% dos estudantes (60 pessoas) não estiveram envolvidos em episódios nos últimos três meses; 36,5% (147 estudantes) ocuparam simultaneamente as posições de alvo, autor e testemunha[cite: 2].
* **Assimetria de gênero na saúde mental:** Meninas apresentam prevalências expressivamente mais altas de autolesão/cutting (+30,0 p.p.), sintomas depressivos graves no PHQ-9 (+24,1 p.p.) e ideação suicida (+15,8 p.p.) em comparação aos meninos.
* **Recorte interseccional:** A autolesão atinge 48,1% entre meninas negras e 46,2% entre meninas pardas, evidenciando o acúmulo de desigualdades na interseção entre gênero e raça/cor.
* **Agravamento no percurso escolar:** Entre as meninas, os indicadores de sofrimento psíquico intensificam-se na transição do Ensino Fundamental II para o Ensino Médio.

---

## Estrutura do Repositório

```text
onde-ninguem-ve-mo810/
├── 1_preprocessamento.ipynb           # Auditoria das 197 variáveis, dados ausentes ('.') e limpeza
├── 2_analiseInterseccional.ipynb      # Análises estatísticas e visualizações interseccionais
├── Diccionario_preguntas_Tabela.xlsx  # Dicionário de variáveis reconstruído (rastreabilidade)
├── figuras/
│   └── venn_papeis_bullying.png       # Visualização da sobreposição de papéis no bullying
└── README.md
