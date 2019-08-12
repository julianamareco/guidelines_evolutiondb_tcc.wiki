## Protocolo
***
Em cenários modernos de desenvolvimento de software que incluem tarefas automatizadas em pipelines de integração contínua, a definição de procedimento para evolução de bancos de dados se torna obrigatória. Uma vez que SGBDs não proveem instruções para procedimentos de evolução de modelos físicos de banco de dados, cabe à equipe de desenvolvimento decidir quais estratégias para evolução adotar. Ou seja, a definição de procedimentos/sub-rotinas de evolução depende do know how dos desenvolvedores quanto à linhas guia, ferramentas e boas práticas que permitam a automação destas rotinas via scripts para pipelines de integração contínua. Neste sentido, a literatura da área carece de um mapeamento das propostas para a definição dos procedimentos de evolução de bancos de dados em contextos específicos de projetos de desenvolvimento de software.

### Estrutura das Questões
* **População**:Todo estado da arte que engloba tanto a academia quanto a indústria.

* **Intervenção**:Evolução de banco de dados∙

* **Contexto**:Todos os contextos do segmento acadêmico e industrial.

* **Resultado**:Práticas/técnicas, tecnologias/ferramentas,guidelines/processos/abordagens

### Questões de Pesquisa

**QP1.** Quais são os domínios de aplicação dos projetos relatados como alvo de práticas de evolução de banco de dados?

**QP2.** Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que são apresentadas para realizam a evolução de banco de dados?

**QP3.** Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/abordagens que apoiam a evolução de banco de dados? 

**QP4.** Quais são os benefícios, malefícios e tendências relatadas pelos estudos?


### String de Busca

|Keywords | Sinônimos|
|--------|-------|
|Database|data model, data base, data-base, schema|
|Evolution|evolutionary, evolutive, refactoring, reengineering, continuous deploy, continuous integration, continuous deliver, continuous release, continuous experiment|

|String de Busca Base|
|-------------------|
| (("automation" OR "configuration management" OR "pipeline" OR "release engineering") AND ("database" OR "data base" OR "data-base" OR "data model" OR "schema") AND ("evolution" OR "continuous delivery" OR "continuous deployment" OR "continuous experiment" OR "continuous integration" OR "continuous release" OR "evolutionary" OR "evolutive" OR "reengineering" OR "refactoring")) |

| Nome da Base| URL |
| ------------- | ------------- |
|ACM Digital Library|http://portal.acm.org|
|EI Compendex|http://www.engineeringvillage.com|
|IEEE Digital Library|http://ieeexplore.ieee.org|
|Science Direct|http://www.sciencedirect.com|
|Scopus|http://www.scopus.com|
|Springer Link|http://link.springer.com|

### Critério de Seleção

|ID|Critério de Inclusão|
|----------|---------|
|CI01| Estudos direcionados a evolução de banco de dados|

|ID|Critério de Exclusão|
|----------|---------|
|CE01| Estudos que escritos em outras linguagens além do inglês|
|CE02| Estudos que não abordem assuntos relacionados a evolução de banco de dados|

### Estratégia de Pesquisa

Um estudo de mapeamento sistemático da literatura de acordo com o seguinte protocolo:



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