Após a aplicação dos critérios de qualidade, foi realizada a extração de dados dos estudos aceitos utilizando o formulário de extração. A análise dos estudos foi realizada nos 91 aceitos. Portanto, será apresentado os resultados relacionados as respostas das questões de pesquisa.

Com a extração dos dados dos artigos foi possível montar um gráfico de estudos por ano. Neste gráfico podemos ver que, apesar de em alguns altos e baixos, os estudos relacionados a evolução de banco de dados e suas derivações se mostra um tópico atual de pesquisa.

INSERIR AQUI O GRÁFICO DE ESTUDOS POR AANO !!!!!!

A seguir, apresenta-se a análise pontual das questões de pesquisa.

**QP1.** Quais são os domínios de aplicação dos projetos relatados como alvo de práticas de evolução de banco de dados?

Após a análise parcial dos estudos selecionados, é possível observar que a maioria dos estudos não aborda um domínio específico de aplicação e sim um tipo de banco de dados específicos. Sabendo disto, foram identificados, sem a especificação, nove estudos focados em bancos de dados relacionais (A56, A84, A57, A27, A14, A11, A06, A04, A55), seis estudos focados somente em banco de dados que utilizam a linguagem sql para realizar seu gerenciamento (A90, A81, A58, A28, A88, A47). Outros bancos relacionais que também foram o foco de alguns estudos, como o PostgreSQL (A91), Oracle (A66) e XML com um modelo relacional (A23), com um estudo apresentado para cada tipo de banco mencionado.

Seguindo a análise desta questão de pesquisa, foram encontrados: Um estudo que apresenta o uso do banco nosql MongoDB e práticas ágeis, para realizar o dc (A61); Três estudos que também apresentam foco em nosql, entretanto, sem a especificação de um banco de dados (A61, A29, A78); Outros estudos focaram no processo de evolução em um nível de abstração mais alto, como em modelos er, como tratado no estudo A16, além disto este mesmo estudo também tem como foco um modelo relacional apresentado como objetivado.

Alguns estudos utilizam outros tipos de banco de dados, como em A22 cujo foco é multi tenancy, seguido do A59 que tem como objetivo o Data Warehouse e que apresenta um modo de apoiar a evolução em Data Marts. Entretanto, foram encontrados dois estudos que são independentes do domínio (A85, A72). Houveram estudos que explicitaram os domínios de spl (A32) e _Software_ como um serviço (A71). Existem estudos (A02, A42) que tem o objetivo de auxiliar um Sistema de Banco de Dados e um Sistema de Banco de Dados Federados a realizar a evolução, respectivamente.

Até o momento, os demais estudos não apresentam explicitamente o tipo ou domínio do banco de dados, mas oferecem um exemplo de uso. Sabendo-se disto, foi possível categorizá-los por Adaptação de Aplicativos (A19), Linguagem de Programação JAVA (A01, A78), Modularização de Banco de Dados (A40), Banco de dados MySQL (A09), Sistemas de informação da Web (A43) e Banco de Dados atuais (A48).

**QP2.** Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/ abordagens que são apresentadas para realizar a evolução de banco de dados?

A maioria dos estudos não apresenta uma maneira de realizar a evolução de banco de dados. Entretanto, podemos citar algumas encontradas até o momento. Entre elas, a mais popular é o uso de abordagens juntamente com ferramentas, em cerca de treze estudos apresentam esta alternativa. Outro modo apresentado seria através do uso de modelos propostos, onde são expressados ambas versões do banco e a relação entre si, (A17, A58). Dois estudos tinham proposta de novas linguagens para evoluir o banco (A26, A85). Também foram encontrados dois artigos que apresentavam _frameworks_ com o mesmo intuito (A05, A29). Extensões de ide e de Linguagens já utilizadas no cenário de desenvolvimento, como sql, também são utilizadas para realizar de maneira (semi-)automatizada a evolução do banco de dados.

Em decorrência de não apresentar uma contribuição substancial, mas sim discutir como o engenheiro de software deve proceder para realizar a evolução, alguns estudos foram classificados como outros (A04). Dentro desta categoria também foram encontrados um ambiente para evolução, um kit de ferramentas, um Sistema, um esquema proposto. Além desses, também foram encontrados um \ac{smo}, responsável por definir uma série de modificações de esquema através de operações, os smo são consideravelmente utilizados em outras propostas para evolução. Na Tabela \ref{tab:realizamevolucao}, é possível encontrar mais detalhes relacionados a cada modo mencionado.


| ID  | Tipo      | Descrição                                                                                                                                                                                               |
|-----|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A01 | Abordagem | Abordagem baseada em representação genérica de esquemas e em uma definição formal de transformação e mapeamentos de esquemas\.                                                                          |
| A02 | Abordagem | Abordagem baseada na linguagem Prolog com o objetivo de adicionar restrições no banco de dados através da criação de um modelo\.                                                                        |
| A04 | Outros    | Conciliam ou harmonizam novas regras do banco de dados com as antigas, a fim de manter a consistência\.                                                                                                 |
| A05 | Framework | Framework para refatoração de banco de dados, baseado em lógica epistêmica,usa um agente para descobrir e resolver inconsistências e analisa o impacto das alterações nas consultas\.                   |
| A09 | Abordagem | Abordagem para a evolução de esquemas, que suporta a compatibilidade com as versões anteriores para isso é utilizado as views\.                                                                         |
| A10 | Abordagem | Abordagem suportada por de teste unitário para o código de aplicativo que acessa bancos de dados com o objetivo de avaliar proativamente o código em relação ao banco de dados alterado\.               |
| A14 | Abordagem | Abordagem para evolução de esquema de banco de dados\.                                                                                                                                                  |
| A16 | Abordagem | Abordagem para a evolução do esquema através de alterações no esquema Entidade\-Relacionamento \(ER\) de um banco de dados\.                                                                            |
| A17 | Modelo    | Modelo formal capaz de migrar o banco de dados partindo das refatorações que foram criadas no código de aplicação\.                                                                                     |
| A26 | Linguagem | Linguagem de referência para implementações produtivas de evolução de banco de dados em sgbd denominada CoDEL\.                                                                                         |
| A28 | Abordagem | Abordagem para evolução de banco de dados, no contexto de Integração Contínua, utilizando versões do mesmo banco\.                                                                                      |
| A29 | Framework | Framework para evolução controlada de esquemas no desenvolvimento de aplicativos em relação a armazenamentos de dados nosql\.                                                                           |
| A32 | Outros    | Kit de ferramentas de evolução de banco de dados para o SPL\.                                                                                                                                           |
| A33 | Outro     | Ambiente CASE que possui funções para engenharia direta e reversa de banco de dados e assistente no processamento de esquemas\.                                                                         |
| A35 | Abordagem | Abordagem de derivação de esquemas para a evolução através de mudanças no esquema Entidade\-Relacionamento\.                                                                                            |
| A39 | Abordagem | Abordagem baseada no conhecimento para apoiar a evolução do esquema de banco de dados contábil dinâmico em um contexto de modelagem de dados baseado em objeto\.                                        |
| A47 | Extensão  | Extensão viável e poderosa para a linguagem sql adaptada para o gerenciamento da evolução\.                                                                                                             |
| A48 | Outros    | Esquema concluído estendido que registra atributos juntamente com suas incompatibilidades\.                                                                                                             |
| A55 | Abordagem | Abordagem baseada em modelos que gerencia e realiza a evolução\.                                                                                                                                        |
| A58 | Modelo    | Modelo de tempo de execução que realiza a evolução do esquema de banco de dados e analisa o código fonte facilitando a configuração\.                                                                   |
| A59 | Abordagem | Abordagem que adapta o MS e é baseada em um conjunto de operadores algébricos\.                                                                                                                         |
| A78 | Abordagem | Abordagem automática para inferir o esquema de um banco de dados nosql sem esquema e analisar sua evolução ao longo do tempo\.                                                                          |
| A85 | Linguagem | Linguagem de duas camadas ortogonal às linguagens de especificação baseadas em estado, podendo ser um complemento para tais\.                                                                           |
| A88 | Outros    | Schema Modification Operators \(SMO\), denominado PRISM \+\+\.                                                                                                                                          |
| A89 | Outros    | Sistema apresentado pelo artigo utiliza o BiDEL que é uma linguagem de evolução de banco de dados que tem o objetivo de evoluir o banco de forma automatizada depois de especificadas suas alterações\. |
| A90 | Extensão  | Extensão do Visual Studio que suporta a evolução automática de artefatos de mapeamento objeto\-relacional no Microsoft Entity Framework\.                                                               |
| A91 | Abordagem | Abordagem para implantar vários esquemas ativos simultaneamente e migrar dados entre esses esquemas\.                                                                                                   |


\textbf{QP3.}\textit{Quais as práticas/técnicas, tecnologias/ferramentas, guidelines/processos/ abordagens que apoiam a evolução de banco de dados ?}

Vários estudos foram encontrados com o objetivo de apoiar a evolução de banco de dados. Com oito estudos, o uso de abordagens caracteriza a maioria dos tipos de trabalhos anualizados até o momento (A66, A78, A55, A19, A48, A59, A91, A72) e de ferramentas (A29, A07, A22, A90, A43, A28, A57, A01). Se observa que modelos também são muito utilizados como apoio à evolução de banco de dados, já que foram encontrados seis estudos utilizando ou propondo modelos com a finalidade de expressar mais informações relacionadas à evolução (A35, A07, A13, A58, A60, A23). \textit{Frameworks} (A81, A84, A25, A47), Processos (A10, A40, A11, A73), Sistemas (A31, A03, A06, A89) e Tecnologias (A16, A14, A72) são mencionados por quatro estudos e também são utilizados para realizar a evolução.

Outro modo de apoio à evolução é através do uso de técnicas, apresentadas apenas num artigo (A04). Foram encontrados também estudos que usam arquiteturas (A15, A71, A56), mecanismos para apoiar alguma etapa como, por exemplo, a migração de dados entre um esquema antigo para um esquema evoluído, também tiveram destaque (A42, A37). 

Dentre os estudos analisados até o momento foi encontrada uma Linguagem que tem o objetivo somente de realizar a evolução do Banco de Dados (A02). A lógica epistêmica, que é uma lógica complementar a lógica clássica que trata dos conhecimentos, também foi utilizada (A05). Seguido da lógica epistêmica, também apareceram outros modos como metodologia para realizar o gerenciamento (A77), estratégias de como realizar a evolução (A61), uma plataforma de apoio (A27). Os SMOs (A88) também foram utilizados como apoio à evolução juntamente com \textit{Guidelines} (A33) de como esta atividade pode ser realizada. Na tabela \ref{tab:apoioevolucao}, é possível verificar mais detalhes relacionados a cada estudo que apoia a evolução de banco de dados.

\fontsize{11.5}{13}\selectfont
\begin{longtable}{llp{12cm}}
\caption{Detalhes dos apoios à evolução de banco de dados}
\label{tab:apoioevolucao}\\
\hline
\multicolumn{1}{c}{\textbf{ID}} & \multicolumn{1}{c}{\textbf{Tipo}} & \multicolumn{1}{c}{\textbf{Descrição}} \\ \hline
\endhead

A33 & Outros & Quatro estratégias importantes para lidar com evolução, ou seja, manutenção antecipada, manutenção reversa, engenharia reversa e antecipação do projeto. \\
A35 & Modelo & Modelo entidade relacionamento (ER) \\
A42 & Mecanismo & Mecanismo de visualização aprimorado com recursos de importação/exportação. \\
A66 & Abordagem & Abordagem para adaptar dinamicamente as visualizações de acordo com as mudanças de esquema. \\
A78 & Abordagem & Abordagem detecta e avisa sobre riscos potenciais, como mudanças na estrutura de dados do passado, incompatibilidade de tipos de dados e perdas de dados. \\
A81 & \textit{Framework} & \textit{Framework} que suporta a evolução simultânea de modelos de dados orientados a objetos e esquemas relacionais com respeito a um mapeamento relacional de objetos suportado por ferramentas. \\
A29 & Ferramenta & \ac{ide} a qual é integrada. \\
A16 & Tecnologia & Esquema Entidade-Relacionamento. \\
A37 & Mecanismo & Mecanismo de apoio de ponta a ponta à evolução de esquema de banco de dados. \\
A61 & Outros & Estratégias para evolução de esquema lento de longo prazo escalável em armazenamentos de dados \ac{nosql}. \\
A07 & Modelo & Modelo para registrar a evolução do esquema e um mecanismo para gerenciar catálogos e conjuntos de dados quando ocorrem mudanças \\
A04 & Técnica & Técnicas de banco de dados para descobrir novas regras. \\
A02 & Linguagem & Linguagem Prolog. \\
A31 & Sistema & Sistema de gerenciamento de versão para evolução de esquema. \\
A10 & Processo & Testes unitários e estratégias de teste. \\
A03 & Sistema & \ac{dss} para sistemas de banco de dados (DBS) baseado na filosofia e metodologia de controle adaptativo e confiabilidade. Além disso, arquitetura de quatro esquemas que promete a independência do modelo de dados. \\
A22 & Ferramenta & Ferramenta, a AutonomousDB, que utiliza conceitos de Computação Autonômica aplicada ao \acp{sgbd}, para auxiliar o DBA na tarefa de evolução do esquema e atualização de propagação \\
A14 & Tecnologia & Instruções MOFScript com instruções \ac{sql} para realizar as transformações. \\
A55 & Abordagem & Abordagem para medir possíveis impactos nas modificações e utiliza tecnologias como eclipse, QVT, \textit{model transformations} e EMF. \\
A19 & Abordagem & Abordagem (AppCatchupDB) para adaptar automaticamente aplicativos de \textit{software} à evolução de seus bancos de dados. \\
A27 & Outros & Plataforma que manipula a evolução de dados em bancos de dados orientados por colunas de maneira eficiente (CODS). \\
A13 & Modelo & Modelo baseado em gráficos que captura, de maneira uniforme, relações, visualizações, restrições e consultas. \\
A15 & Arquitetura & Arquitetura para gerenciar a evolução do banco de dados com uma estratégia avançada. \\
A84 & \textit{Framework} & Estrutura de evolução de esquemas baseada em uma abordagem algébrica (CHiSEL) que introduz operadores relacionais compostos estendidos e de nível superior adaptados à tarefa de evolução de esquemas. \\
A77 & Outros & Metodologia para gerenciar evoluções de banco de dados, explorando duas ontologias. \\
A90 & Ferramenta & Visual Studio apoia já que o MoDEF depende do mesmo para funcionar. \\
A58 & Modelo & Modelo para retirar as informações de mapeamento do estado de tempo de execução do aplicativo. \\
A43 & Ferramenta & PRISM, uma ferramenta que suporta a atividade temporal e suscetível a erros da evolução de esquema. \\
A25 & \textit{Framework} & Estrutura para gerenciar avidamente a evolução de esquema em armazenamentos de documentos \ac{nosql} sem esquema. \\
A40 & Processo & Processo para conduzir a evolução do esquema de banco de dados, estendendo a modularização do banco de dados para funcionar de maneira evolucionária. \\
A48 & Abordagem & Abordagem paramétrica para resolver inconsistências de acordo com as necessidades do aplicativo. \\
A60 & Modelo & Modelos conceituais para mudanças de esquema condicionais com muitas propriedades desejáveis que são essenciais para relações que são tuplas com diferentes esquemas. \\
A59 & Abordagem & Abordagem de duas fases a primeira compara o novo requisito com o MS (o que caracteriza um data mart) para detectar os novos elementos de requisito \\
A06 & Sistema & Sistema chamado Tess que usa modelos para reconhecer mudanças de tipo comparando esquemas e então produz um transformador que pode atualizar dados em um banco de dados para corresponder a uma versão mais nova do esquema. \\
A28 & Ferramenta & Ferramenta para realizar a evolução de bando de dados o QuantumDB, em desenvolvimento. \\
A47 & \textit{Framework} & \textit{Framework} coerente baseado em gráficos para capturar o efeito de possíveis mudanças no \textit{software} de banco de dados de um Sistema de Informações. \\
A91 & Abordagem & Para realizar a criação das tabelas fantasma e criação das views a abordagem utiliza da ferramenta QuantumDB. \\
A88 & Outros & PRISM ++, um \textit{Schema Modification Operators} (SMO), oferece suporte de ponta a ponta para a adaptação de consultas e atualizações através de mudanças estruturais de esquema e evolução de restrições de integridade. \\
A05 & Outros & Lógica epistêmica é a lógica do conhecimentos. Trata dos mecanismos de raciocínio do conhecimento e do processo de revisão de uma base de crenças. \\
A11 & Processo & Processo, com passo a passo e o que fazer para realizar a evolução do banco de dados utilizando refatoração. \\
A89 & Sistema & Sistema que permite a exploração de múltiplas versões de esquema (VESEL) usando consultas de proveniência. \\
A72 & Tecnologia & Repositório de esquemas que é utilizado juntamente com uma Abordagem Preditiva para Evolução do Esquema do Banco de Dados. \\
A57 & Ferramenta & Ferramenta de \textit{software} que permite a visualização do impacto da evolução do esquema através do uso de gatilhos e procedimentos armazenados. \\
A71 & Arquitetura & Arquitetura de metadados \textit{Multi-version}. \\
A56 & Arquitetura & MeDEA, uma arquitetura de evolução de banco de dados com propriedades de rastreabilidade. \\
A23 & Modelo & Modelo axiomático que fornece uma solução geral para o problema de suportar a evolução de um esquema de banco de dados XML. \\
A73 & Processo & Processo para apoiar a evolução do banco de dados propondo uma solução para reduzir a intervenção humana necessária para manter os processos de troca de dados após a evolução do esquema.. \\
A01 & Ferramenta & DB-MAIN , uma ferramenta de modelagem genérica dedicada à engenharia de aplicações de bancos de dados e, em particular, ao design de banco de dados, engenharia reversa, reengenharia, integração, manutenção e evolução. \\
A41 & Ferramenta & Ferramenta de projeto de banco de dados chamada de EDO (\textit{Evolutionary Database Optmizer}) que tem o objetivo de gerar um conjunto inicial de representações internas preliminares para um dado modelo de dados conceitual.
\end{longtable}
\normalsize

Uma vez que muitos artigos foram analisados e classificados para as questões de pesquisa, foi possível criar um gráfico de bolha, como ilustra a Figura \ref{fig:graficobolha}. Neste gráfico, apresenta-se os atributos de qualidade associados com atividades que visam evoluir ou apoiar a evolução de bancos de dados. Nesse gráfico pode ser observado a qual categoria de evolução cada um dos estudos aborda, com seus respectivos identificadores.

\begin{figure}[p]
	\includegraphics[angle=90, width=340pt]{img/graficobolha.jpg}
	\centering
	\caption{Métodos de realizar e abordar evolução de banco e suas categorias}
	\label{fig:graficobolha}
\end{figure}

\

\textbf{QP4.}\textit{Quais são os benefícios, malefícios e tendências relatadas pelos estudos?}

De acordo com a análise parcial, é possível salientar alguns benefícios apresentados pela adoção da evolução de banco de dados, como: 1) uma melhor rastreabilidade entre evoluções e dados entre as tabelas; 2) praticidade na realização da evolução, já que algumas soluções não precisam especificar todos os dados relacionados às mudanças; 3) simplicidade, uma vez que algumas arquiteturas propostas tendem a simplificar toda a evolução do banco de dados; 4) adaptabilidade é um ponto forte apresentado foram as migrações de dados, onde torna-se possível migrar os dados entre versões dos bancos, o que sem estas tecnologias torna-se uma tarefa muito complicada; 5) corretude, já que atualmente  existem soluções que podem sugerir correções a serem realizadas em cima do esquema do banco de dados e notificar automaticamente possíveis riscos e incompatibilidades, e; 6) manutenibilidade, já que a utilização de \textit{views} permite isolar o problema da evolução com uma camada entre o sistema e o banco, assim quando o banco for evoluído o sistema não é totalmente afetado.

Outras soluções podem ser encontradas no apoio deste processo como o controle das versões do banco, com representação visual dessas versões no formato de grafo dirigido. Os seguintes atributos de qualidade são observados: 1) Reduções de esforço, como no caso de Armazém de dados, existem propostas que tem o intuito de propagar alterações realizadas entre todos os seus subconjuntos, minimizando assim o esforço necessário para a evolução; 2) Coevolução de dados e esquemas \ac{sql}, já que devido a possibilidade de se conseguir realizar uma fácil relação entre as versões de um esquema de banco de dados, propostas de modelos para especificar transformações de modelos foram muito citadas; 3) Automações do processo, como encontrado em relatos de soluções apresentadas por estudos mais atuais, estão focadas no aumento de desempenho, \textit{deploy} contínuo e evolução do banco durante a manutenção do sistema, e 4) Alterações em \textit{runtime}, já que estas operações ocorrem sem que banco de dados fique fora do ar, ou seu usuário perceba e alta escalabilidade, fornecendo também outros atributos como liberdade e flexibilidade para realizar alterações.

Mesmo com todos os benefícios citados, ainda existem problemas dentro do cenário de evolução de banco de dados, como: 1) Imaturidade da tecnologia, já que observa-se uma falta de garantia que as tecnologias propostas funcionam em todos os casos, pois algumas não possuem avaliação ou até mesmo estão em fase de desenvolvimento; 2) Desempenho, uma vez que parte das abordagens não se preocupa com este fator, o que pode gerar gargalos e impactar diretamente no \textit{software} que utiliza o banco de dados evoluído, além de viabilizar possíveis problemas nas consultas; 3) Processo manual para o controle da evolução de banco  de dados.  Algumas abordagens tentam reduzir a quantidade de escolhas cruciais que o mantenedor precisa fazer, entretanto este profissional ainda é responsável por verificar todo o risco de utilizar alguma das abordagens propostas ou evoluções indicadas; 4) Limitações de escopo, pois as soluções apresentadas muitas vezes estão vinculadas a uma tecnologia ou ferramenta específica o pode acabar limitando o seu uso; 5) Inconsistências e perda de dados, pois mesmo que algumas soluções realizem a migração de dados, nem todos as necessidades estão mapeadas, podendo acarretar possíveis perdas de dados em alguns casos de coevolução de modelos e dados, e 6) Incompatibilidade entre versões de sistemas que assistem a evolução, o que pode gerar um alto custo para manter a evolução do banco.

Sabendo dessas dificuldades no cenário de evolução, os estudos mapeados até o momento apresentam algumas tendências: 1) Transformações bidirecionais, ajudando na tradução de um modelo para o outro, gerando de alguma forma um rastro utilizável por sistemas de gerenciamento das atualizações; 2) Modularização, que para o contexto de banco de dados com módulos configura uma tendência de pesquisa. Pode-se destacar aqui a criação de alguma linguagem de definição de módulos para que assim possa se gerar ou extrair dados para a evolução do banco de acordo com os módulos desenvolvidos, além de ferramenta assistivas para aumentar o nível de abstração das entidades do sistema; 3) Isolamento do problema, uma vez que o uso de \textit{views} se apresentou como prática promissora para gerenciar alterações e isolar os problemas decorrentes da execução de novas iterações do processo de desenvolvimento. Entretanto, faltam estudos que explorem diferentes  técnicas de utilização de \textit{views}; 4) Suporte ferramental como \textit{plugins}, que caracteriza outra tendência para a inserção de tecnologias de evolução de banco nos \acp{sgbd} atuais; 5) \textit{Guidelines}, projetadas com o intuito de ajudar o mantenedor a escolher qual a melhor estratégia de evolução. Uma possível proposta apresentada pelos estudos seria a criação de modelos que capturem as compensações de acordo com a escolha; 6) Visualização de dados, já que foram apresentadas também como promissor estudos tratando do aumento nas técnicas de visualização das evoluções e sua interdependência com artefatos do processo de software, e 7) O suporte ferramental de evolução para diversos \acp{sgbd}, que pode tornar possível a realização de mais testes na indústria, juntamente com configurações dinâmicas. 

Como tecnologias a serem utilizadas foram indicados duas boas perspectivas: o uso de ontologias para os esquemas de banco de dados, e o uso de práticas de \ac{mdd} para aumentar o nível de abstração e aumentar o dinamismo. Outra possibilidade é quanto ao fornecimento destas tecnologias centradas em \acp{sgbd} também nas IDEs, pois, juntamente com a identificação de padrões e sequências de evolução, tornaria possível ativar evoluções através de gatilhos, além de um modo de medir o impacto das decisões tomadas pelos desenvolvedores. Devido a possibilidade de se manter o histórico, para o mapeamento entre os esquemas, também foram apresentadas tendências de integrar da evolução com o aprendizado de máquina.