# Cronograma

## Datas Importantes

| Atividade                                 |  Data   |
|:------------------------------------------|---------|
| ~Entrega da Proposta~                     | ~28/02~ |
| Data Limite para Defesa                   |  16/05  |
| Data Limite para Entrega do TCC Corrigido |  26/05  |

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

## 30/03/2022 (A+P)
- Validação dos resultados prova de conceito -> Implementar a navegação em C++
- Discussão sobre a narrativa do artigo
    - Sketch CountMin funciona como um filtro mas, sendo navegável, pode ser utilizado diretamente
    - Uma vez que as leituras acabam, o modelo HashTable pode ser utilizado para reduzir o tamanho do sketch
        - A HashTable é construída a partir da navegação no sketch, sendo adicionados os vértices que são encontrados
- Continuar guardando todos os k-mers iniciais, e deixar para pensar em uma forma diferente de definir os k-mers iniciais da navegação quando isso se mostrar um problema
- Usar o genoma da *E. Coli* [7] para o teste
    - Primeiro simulando as leituras sem erro
    - Depois usando um dataset de leituras reais do SRA [8]


## 23/03/2022 (A+P+N)

## 16/03/2022 (A+P)
- Resultados da utilização da multiplicação e soma modular (o problema persistiu)
    - Tentar ainda: a troca do tamanho da tabela para que não seja uma potência de 2, e exploração de outras possíveis fontes para o problema.

## 09/03/2022 (A+P)
- Conversa sobre resultados do hashing para o modelo CountMin (quantidade muito pequena de posições ocupadas em cada linha, resultando em muitas colisões)
    - Possíveis soluções: Atualizar a função de hashing para usar multiplicação e soma modular, utilizar um W que não seja potência de 2
- Investigação quanto as formas de definir um ponto de partida para a exploração
    - Exploração do código fonte do Minia buscando como foi feito ali

## 04/04/2022 (A+P)
- Conversa sobre resultados da Hash Table e função de hash para o modelo CountMin + Filtro de Bloom
- Planejamento para começo da escrita da monografia (começando pelos experimentos uma vez que as implementações dos dois modelos estejam finalizadas)
- Conversa sobre possíveis próximos passos depois da avaliação desses dois modelos: apresenta-los comparativamente, e depois propor uma alternativa "meio-termo" fazendo uso dos dois
- Usar o UFPEThesis como modelo e o professor compartilhou o documento de orientações gerais

## 23/02/2022 (A+P)
- Discussão sobre implementação da Hash Table usando Fibonacci hashing, avaliando quantidade de falsos positivos e colisões de hash e fingerprint simultâneas.
    - Taxa de FP foi por volta de 10% para um alfa = 0.5, e tem relação linear com alfa.
    - Fibonacci hashing oferece uma distribuição muito boa tanto de hash quanto de fingerprints
- Discussão sobre o processo de estimativa do número de k-mers (e, consequentemente, do tamanho necessário da Hash Table) baseado num conjunto inicial de *reads*, dado o tamanho total da sequência, e a cobertura das leituras.
- Estudar e implementar o modelo CountMin + filtros de Bloom
    - Usar o CountMin de forma semelhante a [4] para fazer a contagem dos diferentes k-mers, considerando um k-mer presente quando essa contagem for superior a um determinado *threshold* (ex.: a cobertura). Guardar, junto com o count, 4 bits com as *out edges* num esquema semelhante ao filtro de Bloom (as arestas são marcadas em todos os *buckets* associados com o dado k-mer, e as arestas de um k-mer são encontradas fazendo um & entre esses bits de todos os buckets). Uma possibilidade sendo que essa informação de arestas só é adicionada uma vez que a contagem ultrapassa o *threshold* definido.
- Concluir a proposta do TG (*deadline* 28/02/2022):
    - Título
    - Resumo (máx. 10 linhas)
    - Possíveis Avaliadores
    - Cronograma
    - Assinaturas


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

[7] [Genoma *E. Coli*](http://ftp.ensemblgenomes.org/pub/bacteria/release-52/fasta/bacteria_0_collection/escherichia_coli_str_k_12_substr_mg1655_gca_000005845/dna/)

[8] [SRA](https://www.ncbi.nlm.nih.gov/sra/?term=Escherichia+Coli+k+12+mg1655+WGS)