## Protocolo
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
|**QP2.** |Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que são apresentadas para realizam a evolução de banco de dados?|
|**QP3.** |Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que apoiam a evolução de banco de dados? |
|**QP4.**| Quais são os benefícios, malefícios e tendências relatadas pelos estudos?|

#### Estratégia de Pesquisa

Para realizar a pesquisa foram utilizadas bases de dados digitais que possuemmecanismos de buscas, que utilizam palavras-chave e que contêm estudos na área dacomputação. As bases de dados utilizadas foram: ACM Digital Library, EngineeringVillage (Compendex), IEEE Xplore, ScienceDirect4, SCOPUS e SpringerLink. Coma finalidade de definir a string de busca, utilizamos palavras-chave e sinônimos.

##### Palavras-Chave e Sinônimos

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

### Critério de Seleção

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

Para responder ao critério CE3, foi utilizada a ferramentaGoogle Trends para identificar quais os tipos de bancos de dados mais utilizados atualmente. O objetivo desse critério de exclusão é limitar os tipos de banco apenas aos que estão em alta. Para isso,foi realizada uma comparação entre Banco de Dados Relacional, NoSQL, Banco de Dados Orientado a Objeto e Banco de Dados Distribuído relacionado a quantidade de busca nosúltimos cinco anos. Através dessa comparação foi possível observar que os tipos de bancode dados mais procurados são o Banco de Dados Relacional e o NoSQL. Também, que osBancos de Dados Orientados a Objetos e Banco de Dados Distribuídos são muito menosutilizados do que os outros dois anteriormente discutidos. Dessa forma, os dois menos usados foram excluídos devido a seu baixo uso serconstante comparado aos demais



## Formulário de Extração de Dados
***
| Dados a Extrair | Descrição |
|-------|-------|
|Título|String|
|Autor(es)|String|
|Ano|String|
|O objetivo está claro?|String|
|Quais são as práticas ou técnicas para realizar a evolução do banco de dados?|String|
|Quais são as tecnologias ou ferramentas para realizar a evolução do banco de dados?|String|
|Quais são os guidelines, processos ou abordagens para realizar a evolução do banco de dados?|String|
|Características do modelo de dados|String|
|Quais são os benefícios da proposta de evolução?|String|
|Quais são as malefícios da proposta de evolução?|String|
|Quais são as tendências da proposta de evolução?|String|
|A evolução de banco de dados é pré ou pós o surgimento da entrega contínua ou DevOps?|String|