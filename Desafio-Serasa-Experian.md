Neste case, você precisa implementar uma solução que:  
Consiga buscar tweets com uma determinada “**HashTag**”, por exemplo, covid19. Armazenar os resultados em um datalake (de preferência no formato Parquet) Criar a modelagem dimensional dos dados para serem consumidos pela área de DataViz.
Como sugestão, você poderia usar: 
> Spark – Para extração, escrita e consolidação 
> Airflow – Orquestração do processamento  
> Tópicos que consideramos relevantes:  
> Testes unitários Estrutura de código / Boas práticas de Software Engineering e Data Engineering Modelagem dimensional 

Fluxo de carga de dados:

O fluxo de carga de dados será orquestrado seguindo a estrutura abaixo:

![image](https://user-images.githubusercontent.com/21175816/186541998-2a141597-8310-420c-a285-2a3b18fe8b2d.png)

A solução pode ser disponibilizada na cloud da microsoft azure, utilizando-se de um datafactory para a orquestração dos pipelines de dados de acordo com o fluxo disponibilizado acima. O databricks como solução de ELT, servindo os arquivos parquet gerados no fluxo de "Gold Tables", entregando as fatos e dimensões para que sejam gerados os indicadores que se façam necessários no analysis services e consumidos por ferramentas de visualização como **powerbi **ou **tableau**.

Landscape da solução proposta:

![image](https://user-images.githubusercontent.com/21175816/186543573-a1b7df9c-548a-4050-9723-06c7748524c6.png)




