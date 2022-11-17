Essa fase terá dois momentos, o primeiro será a realização do exercício e estruturação da solução em uma apresentação com até 5 slides (fique à vontade para adicionar exemplos do código) e o segundo será a apresentação da solução para o time técnico. Seguem as instruções: 
Implemente uma solução que: 
• Consiga buscar tweets com uma determinada “HashTag”, por exemplo, covid19. 
• Armazenar os resultados em formato Parquet 
• Criar um Data Lake para que seja possível consolidar dados analíticos por hashtag e posteriormente consultar informações coletadas de forma batch / online. 
 
Recomendamos a utilização das seguintes tecnologias:   
• Spark – Para extração, escrita e consolidação 
• Airflow – Orquestração do processamento 
• Docker / Compose – Para deploy da aplicação 
 
Testes/Tópicos que consideramos importantes: 
• Organização 
• Testes automatizados 
• Boas práticas de Data Engineering 
• Arquitetura 
•  Solução para Deploy em produção 
• Criatividade 


**Fluxo de carga de dados:**

O fluxo de carga de dados será orquestrado seguindo a estrutura abaixo:

![image](https://user-images.githubusercontent.com/21175816/186541998-2a141597-8310-420c-a285-2a3b18fe8b2d.png)

A solução pode ser disponibilizada na cloud da microsoft azure, utilizando-se de um datafactory para a orquestração dos pipelines de dados de acordo com o fluxo disponibilizado acima. O databricks como solução de ELT, promovendo uma carga incremental no fluxo de "**Silver Tables**" e gerando um datamart a partir de arquivos parquet gerados no fluxo de "**Gold Tables**", entregando as fatos e dimensões para que sejam criados os indicadores que se façam necessários no analysis services e consumidos por ferramentas de visualização como **powerbi** ou **tableau**.

**Landscape da solução proposta:**

![image](https://user-images.githubusercontent.com/21175816/186543573-a1b7df9c-548a-4050-9723-06c7748524c6.png)

**Landscape da orquestração proposta:**

Foram estudadas algumas opções de orquestração: 
No Datafactory Studio, utilizando-se de triggers para o agendamento dos processos comunicando-se a partir de linked services com a workspace do databricks.  

![image](https://user-images.githubusercontent.com/21175816/187554820-cbec77d9-6818-466b-a0fd-35e9dc05630a.png)

E a escolhida para este estudo, foi o uso de um workflow dentro da própria plataforma do databricks, agendado para executar a cada 15 minutos, unificando a solução em um único lugar.

![image](https://user-images.githubusercontent.com/21175816/202583160-76f872ad-f645-4c43-8094-d28503dda7e5.png)



**Datamart Desafio Serasa:**

O objetivo inicial com esta modelagem foi a de entregar uma fato que contém todos os atributos obtidos no fluxo de geração "SILVER", e algumas tabelas fato já agregadas de forma a diminuir o processamento na disponibilização para o usuário final em suas ferramentas de visualização.

![image](https://user-images.githubusercontent.com/21175816/187553878-528ff8de-f237-40e6-9dc3-a0c2749331c9.png)

**Pontos de Melhoria:**
* Utilização de secrets para ocultar as credenciais de autenticação do twitter.
* Descobri no final da modelagem dos dados da API o atributo "**Place**" que disponibiliza as coordenadas permitindo a geração de análises por geolocalização dos tweets postados pelos usuários. 
* Apesar de ter conseguido implementar a rotina que promove o fluxo de orquestração no Airflow, como sugerido, não consegui configurá-lo corretamente na plataforma.






