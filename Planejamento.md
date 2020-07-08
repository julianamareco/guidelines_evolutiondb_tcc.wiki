### Protocolo
***
Em cenários modernos de desenvolvimento de software que incluem tarefas automatizadas em pipelines de integração contínua, a definição de procedimento para evolução de bancos de dados se torna obrigatória. Uma vez que SGBDs não proveem instruções para procedimentos de evolução de modelos físicos de banco de dados, cabe à equipe de desenvolvimento decidir quais estratégias para evolução adotar. Ou seja, a definição de procedimentos/sub-rotinas de evolução depende do know how dos desenvolvedores quanto à linhas guia, ferramentas e boas práticas que permitam a automação destas rotinas via scripts para pipelines de integração contínua. Neste sentido, a literatura da área carece de um mapeamento das propostas para a definição dos procedimentos de evolução de bancos de dados em contextos específicos de projetos de desenvolvimento de software.

#### Estrutura das Questões (PICO)
* **População**:Todo estado da arte que engloba tanto a academia quanto a indústria.

* **Intervenção**:Evolução de banco de dados∙

* **Contexto**:Todos os contextos do segmento acadêmico e industrial.

* **Resultado**:Práticas/técnicas, tecnologias/ferramentas,guidelines/processos/abordagens

#### Questões de Pesquisa


|ID|Descrição
|----------|-----|
|**QP1.** | Quais são os domínios de aplicação dos projetos relatados como alvo de práticas de evolução de banco de dados?|
|**QP2.** |Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que realizam a evolução de banco de dados?|
|**QP3.** |Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que apoiam a evolução de banco de dados? |
|**QP4.**| Quais são os benefícios, malefícios e tendências relatadas pelos estudos?|

#### Estratégia de Pesquisa

Para realizar a pesquisa foram utilizadas bases de dados digitais que possuemmecanismos de buscas, que utilizam palavras-chave e que contêm estudos na área dacomputação. As bases de dados utilizadas foram: ACM Digital Library, EngineeringVillage (Compendex), IEEE Xplore, ScienceDirect4, SCOPUS e SpringerLink. Coma finalidade de definir a string de busca, utilizamos palavras-chave e sinônimos.

|Palavra-Chave| Sinônimos|
|--------|-------|
|Database|data base, data-base, datamodel, data model, schema|
|Evolution|evolutionary, evolutive, reengineering, refactoring|

A fim de transformá-los em umastring, foram utilizados operadores booleanos, o"OR" para reunir os sinônimos e o "AND" associar as palavras-chave. Entretanto, a string construída não pode ser usada em todas asbases de dados da mesma forma, pois cada base de dados possui uma maneira específicade lidar com as palavras-chave e sinônimos.  Nesse sentido, foram adotados métodosespecíficos para construirstringsde buscas equivalentes para cada base de dados. 

|String de Busca|
|-------------------|
| (database OR "data base" OR" data-base" OR datamodel OR "data model" OR schema) AND (evolution OR evolutionary OR evolutive OR reengineering OR refactoring) |

| Nome da Base| URL |
| ------------- | ------------- |
|ACM Digital Library|http://portal.acm.org|
|EI Compendex|http://www.engineeringvillage.com|
|IEEE Digital Library|http://ieeexplore.ieee.org|
|Science Direct|http://www.sciencedirect.com|
|Scopus|http://www.scopus.com|
|Springer Link|http://link.springer.com|

#### Critérios de Inclusão e Exclusão

Uma das principais atividades durante o mapeamento é a definição dos Critériosde Inclusão (CIs) e dos Critérios de Exclusão (CEs). Esses critérios selecionam os es-tudos mais apropriados para que o número de artigos de retorno seja reduzido. Nestemapeamento definimos os seguintes CI e CE:

|ID|Critério de Inclusão|
|----------|---------|
|CI01| Estudos direcionados a evolução de banco de dados|

|ID|Critério de Exclusão|
|----------|---------|
|CE1| Estudos que não são escritos em inglês|
|CE2| Estudos que não abordam evolução de banco de dados|
|CE3| Estudos que não abordam bancos de dados atuais|
|CE4| Estudos sobre evolução tecnológica|
|CE5| Estudos que não apresentam práticas/técnicas, tecnologias/ferramentas,guidelines/processos/abordagens para realizar ou apoiar a evolução de banco de dados

Para responder ao critério CE3, foi utilizada a ferramentaGoogle Trends para identificar quais os tipos de bancos de dados mais utilizados atualmente. O objetivo desse critério de exclusão é limitar os tipos de banco apenas aos que estão em alta. Para isso,foi realizada uma comparação entre Banco de Dados Relacional, NoSQL, Banco de Dados Orientado a Objeto e Banco de Dados Distribuído relacionado a quantidade de busca nosúltimos cinco anos. Através dessa comparação foi possível observar que os tipos de bancode dados mais procurados são o Banco de Dados Relacional e o NoSQL. Também, que osBancos de Dados Orientados a Objetos e Banco de Dados Distribuídos são muito menosutilizados do que os outros dois anteriormente discutidos. Dessa forma, os dois menos usados foram excluídos devido a seu baixo uso serconstante comparado aos demais.

![](https://github.com/julianamareco/guidelines_evolutiondb_tcc/blob/SMS/Imagens/googletrends.png)

#### Critério de Qualidade

O propósito dos Critérios de Qualidade (CQs) é verificar quais estudos contribuemmais com os propósitos e motivação dee mapeamento. Dessa forma, as notas geradaspelos critérios não são usadas para eliminar estudos. Definimos os seguintes CQ:

|ID|Descrição|
|----|------|
|CQ1| O estudo apresenta algum domínio de aplicação como alvo de práticas de evoluçãode banco de dados?|
|CQ2| O estudo apresenta alguma prática/técnica, tecnologia/ferramenta,guideline/ processo/abordagem que são apresentadas para **realizar** a evolução de banco de dados?|
|CQ3| O estudo apresenta prática/técnica, tecnologia/ferramenta,guideline/ processo/abordagem que **apoiam** a evolução de banco de dados?|
|CQ4| O estudo apresenta quais são os benefícios, malefícios e tendências na parte deevolução de banco de dados?|
|CQ5| O estudo apresenta uma evolução de banco de dados utilizando integração contínua?|


#### Estratégia de Seleção

A estratégia de seleção foi dividida em oito etapas, onde parte dela foi realizadapor dois pesquisadores. As etapas da estratégia, assim como os pesquisadores envolvidosnelas, são descritos a seguir:
* **Etapa 1**: Base de dados e seleção inicial: asstringsforam geradas por meio daspalavras-chave e sinônimos. A partir delas foram encontrados os estudos em cada base.
* **Etapa 2**: Eliminando duplicados: nesta etapa, dois pesquisadores trabalharamjuntos em uma pré-análise dos artigos a fim de eliminar artigos duplicados.
* **Etapa 3**: Triagem de Título eAbstract: nesta etapa, dois pesquisadores realizarama leitura de título eabstractde cada estudo e aplicaram o critério de inclusão CI1 e oscritérios de exclusão CE1 e CE2.
* **Etapa 4**: Triagem Inclusão e Exclusão: nesta etapa, um pesquisador realizou aleitura completa dos estudos aplicando os critérios de inclusão e exclusão, dando ênfaseaos critérios de exclusão CE3, CE4 e CE5.
* **Etapa 5**: Aplicação Critérios de Qualidade: nesta etapa, um pesquisador realizoua leitura completa dos estudos aplicando os critérios de qualidade a fim derankearosestudos.
* **Etapa 6**: Extração dos Dados: nesta etapa é realizada a extração de dados ba-seada nas questões de pesquisa utilizando um formulário de extração, apresentado naSubseção 3.1.8.
* **Etapa 7**: Análise dos Dados: nesta etapa é realizada a análise dos dados coletadosatravés da extração de dados.

### Checklist de Avaliação de Qualidade
***

#### Questões
| ID | Avaliação de Qualidade |
| ------------- | ------------- |
| AQ01 | O estudo apresenta algum domínio de aplicação como alvo de práticas de evolução de banco de dados? |
| AQ02 | O estudo apresenta alguma práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que são apresentadas para realizam a evolução de banco de dados? |
| AQ03 | O estudo apresenta alguma práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que apoiam a evolução de banco de dados ?|
| AQ04 | O estudo apresenta quais são os benefícios, malefícios e tendências na parte de evolução de banco de dados?|
| AQ05 | O estudo apresenta uma evolução de banco de dados utilizando integração contínua?|

#### Respostas
| Descrição | Peso |
| ------------- | ------------- |
| Sim | 1.0 |
| Parcial| 0.5 |
| Não| 0.0 |

### Formulário de Extração de Dados
***

O formulário de extração é essencial para capturar os dados relevantes dos artigosselecionados, sendo elaborado de modo a ajudar a responder às questões de pesquisa.Dessa forma, os seguintes dados foram extraídos de cada estudo:

| Dados a Extrair | Descrição |
|-------|-------|
|Título|String|
|Autor(es)|String|
|Ano|String|
|O objetivo está claro?|Select|
|Este estudo aborda|Select|
|Qual o domínio de aplicação alvo das práticas de evolução de banco de dados?|String|
|Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que são apresentadas para realizam a evolução de banco de dados?|String|
|Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que apoiam a evolução de banco de dados ?|String|
|Quais são os benefícios da proposta de evolução?|String|
|Quais são as malefícios da proposta de evolução?|String|
|Quais são as tendências da proposta de evolução?|String|