Neste case, você precisa implementar uma solução que:  
Consiga buscar tweets com uma determinada “**HashTag**”, por exemplo, covid19. Armazenar os resultados em um datalake (de preferência no formato Parquet) Criar a modelagem dimensional dos dados para serem consumidos pela área de DataViz.
Como sugestão, você poderia usar: 
* _Spark – Para extração, escrita e consolidação_
* _Airflow – Orquestração do processamento_
* _Tópicos que consideramos relevantes:_
  _Testes unitários Estrutura de código / Boas práticas de Software Engineering e Data Engineering Modelagem dimensional_

**Fluxo de carga de dados:**

O fluxo de carga de dados será orquestrado seguindo a estrutura abaixo:

![image](https://user-images.githubusercontent.com/21175816/186541998-2a141597-8310-420c-a285-2a3b18fe8b2d.png)

A solução pode ser disponibilizada na cloud da microsoft azure, utilizando-se de um datafactory para a orquestração dos pipelines de dados de acordo com o fluxo disponibilizado acima. O databricks como solução de ELT, promovendo uma carga incremental no fluxo de "**Silver Tables**" e gerando um datamart a partir de arquivos parquet gerados no fluxo de "**Gold Tables**", entregando as fatos e dimensões para que sejam criados os indicadores que se façam necessários no analysis services e consumidos por ferramentas de visualização como **powerbi** ou **tableau**.

**Landscape da solução proposta:**

![image](https://user-images.githubusercontent.com/21175816/186543573-a1b7df9c-548a-4050-9723-06c7748524c6.png)

**Landscape da orquestração proposta:**

Foram estudadas duas opções de orquestração. Uma que unifica todos os notebooks em uma única execução e a segunda, que optei por manter, pois facilita a visualização do fluxo completo e possíveis falhas que possam vir a ocorrer ao longo do processamento. 

![image](https://user-images.githubusercontent.com/21175816/187554820-cbec77d9-6818-466b-a0fd-35e9dc05630a.png)


**Datamart Desafio Serasa:**

O objetivo inicial com esta modelagem foi a de entregar uma fato que contém todos os atributos obtidos no fluxo de geração "SILVER", e algumas tabelas fato já agregadas de forma a diminuir o processamento na disponibilização para o usuário final em suas ferramentas de visualização.

![image](https://user-images.githubusercontent.com/21175816/187553878-528ff8de-f237-40e6-9dc3-a0c2749331c9.png)

**Pontos de Melhoria:**
* Utilização de secrets para ocultar as credenciais de autenticação do twitter.
* Descobri no final da modelagem dos dados da API o atributo "**Place**" que disponibiliza as coordenadas permitindo a geração de análises por geolocalização dos tweets postados pelos usuários. 
* Apesar de ter conseguido implementar a rotina que promove o fluxo de orquestração no Airflow, como sugerido, não consegui configurá-lo corretamente na plataforma.






