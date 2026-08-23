# Data_analytics_Neo4j
This repository contains a data URL used to load various tweets for analysis in a blank Neo4j sandbox, with the aim of identifying shared hashtags.

## Why I do that? 
  A análise consistiu em identificar os padrões de comportamento e engajamento na rede social a partir de uma base de dados coletada.
O objetivo principal foi mapear o comportamento dos usuários, descobrindo qual foi o perfil mais ativo (maior
engajamento) e qual o equipamento/dispositivo tecnológico mais utilizado para o envio
dessas
mensagens.
A estratégia inicial foi analisar minuciosamente a estrutura do arquivo JSON bruto
para localizar as chaves corretas. Identifiquei que os dados do dispositivo estavam na
chave source e o identificador do autor estava em author_id.
A partir daí, a linha de raciocínio consistiu em aplicar filtros nativos do Cypher para
limpar
os
dados
brutos,
estruturar
os
relacionamentos
(
:POSSUI
e :ENVIADO_VIA ) e usar funções de agregação ( COUNT e ORDER BY
DESC ) para ordenar os dados e expor os registros do topo.
Antes de rodar as consultas no Neo4j, eu não fazia ideia de quais seriam os
resultados. Havia uma total imprevisibilidade sobre qual hashtag dominaria os posts ou
qual dispositivo apareceria primeiro.
Após a execução do comando, percebi o poder do banco de dados em grafos para
cruzar informações instantaneamente. A análise dos 5 arquivos importados me permitiu
afirmar com convicção duas descobertas: a grande maioria dos tweets foi postada por
meio de dispositivos Android e o usuário com o ID "15950939" foi o campeão absoluto
de engajamento na rede analisada.
