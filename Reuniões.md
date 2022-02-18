# Cronograma

## Datas Importantes

| Atividade                                 | Data  |
|:------------------------------------------|-------|
| Entrega da Proposta                       | 28/02 |
| Data Limite para Defesa                   | 16/05 |
| Data Limite para Entrega do TCC Corrigido | 26/05 |

## Planejamento

| Mês    |   F   |   F   |   F   |   F   |   M   |   M   |   M   |   M   |   M   |   A   |   A   |   A   |   A   |   M   |   M   |
|--------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| Semana | 02/02 | 09/02 | 16/02 | 23/02 | 02/03 | 09/03 | 16/03 | 23/03 | 30/03 | 06/04 | 13/04 | 20/04 | 27/04 | 04/04 | 11/04 |
| T1     |   *   |   *   |   *   |       |       |       |       |       |       |       |       |       |       |       |       |
| T2     |       |       |   *   |   *   |   *   |   *   |   *   |   *   |   *   |       |       |       |       |       |       |
| T3     |       |       |       |       |       |       |       |   *   |   *   |   *   |   *   |       |       |       |       |
| T4     |       |       |       |       |       |       |       |       |       |       |   *   |   *   |   *   |   *   |  (*)  |


* **T1** Levantamento bibliográfico do estado da arte,com foco nos objetivos em repertoriar as principais técnicas de data sketching para grafos em geral e GdB em particular => Plano de atividades p/ coordenação de TG
* **T2** Desenvolvimento do projeto. Avaliar e propor alternativas e/ou extensões aos métodos identificados na Tarefa T1
* **T3** Análise experimental comparativa do desempenho dos métodos propostos e implementados relativamente a outras alternativas repertoriadas na Tarefa T1
* **T4** Documentação do projeto = escrita da monografia.


## 18/02/2022 (A+P)
- Discussão sobre referência [4]
- Explicação da modelo proposto usando uma hashtable
    - Começar implementação da hashtable usando Fibonacci Hashing [6]
- Estudar um modelo CountMin + Filtro de Bloom

## 09/02/2022 (A+P)
- Referências p/ próx reunião [3][4] [5 seção 3.1]



## 02/02/2022 (A+P)
- Definição do cronograma
- Estudar ref [2] p/ próx reunião


## 26/01/2022 (A+P)
- Discussão geral sobre o problema
- Definição do horário de reuniões semanais (quarta-feira 09h)
- Bibliografia inicial: [1] - começar a ler para discutirmos na próx. reunião


## REFERÊNCIAS

[1] [R. Chikhi, k-mer data structures in sequence bioinformatics, HDR Thesis, 2021](http://rayan.chikhi.name/pdf/RChikhi-HDR.pdf)

[2] [A. Limasset et al, Fast and Scalable Minimal Perfect Hashing for
Massive Key Sets](https://drops.dagstuhl.de/opus/volltexte/2017/7619/pdf/LIPIcs-SEA-2017-25.pdf)

[3] [B. Langmead. Countmin sketch](https://www.youtube.com/watch?v=hJitoHv4rAU) 

[4] [Priyanka Ghosh, Ananth Kalyanaraman. A Fast Sketch-based assembler for genomes](https://dl.acm.org/doi/pdf/10.1145/2975167.2975192) 

[5] [Cormode, Yi. Small Summaries for Big Data](http://dimacs.rutgers.edu/~graham/ssbd.html)

[6] [Skarupke, Malte. Fibonacci Hashing](https://probablydance.com/2018/06/16/fibonacci-hashing-the-optimization-that-the-world-forgot-or-a-better-alternative-to-integer-modulo/)