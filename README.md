# Projeto-neo4j-pesquisa-audiencia-

## Primeiro projeto de modelagem de dados em grafos utilizando o site "Arrows app"!


<img width="3703" height="3854" alt="projeto-rating-serach(PNG)" src="https://github.com/user-attachments/assets/7a964117-ed7c-4da2-9f92-37e7dd45377e" />


Código em Cypher

CREATE (`Michael Brandt`)-[:CREATOR]->(`Chicago PD` {`Release Date`: 2012, `Produced by`: "NBC"})<-[:ACTED_BY]-()<-[:STARRING]-(`Chicago PD`)<-[:WATCHED]-(:User)<-[:_RELATED]-(IMDB:`Rating research`)-[:_RELATED]->(:User)-[:WATCHED]->(`The Pitt` {`Release Date`: 2025, `Produced by`: "HBO"})-[:STARRING]->()-[:ACTED_BY]->(`The Pitt`)<-[:CREATOR]-(`R. Scott Gemmill`),
()<-[:GENRE]-(Severance {`Release Date`: 2022, `Produced by`: "APPLE+"})<-[:WATCHED]-(:User)<-[:_RELATED]-(IMDB)-[:_RELATED]->(:User)-[:WATCHED]->(`28 Days` {`Release Date`: 2002, `Produced by`: "FOX"})-[:STARRING]->()-[:ACTED_BY]->(`28 Days`)<-[:DIRECTED]-(`Danny Boyle`),
()<-[:GENRE]-(`HP The Goblet of Fire` {`Release Date`: 2005, `Produced by`: "WARNER BROS"})<-[:WATCHED]-(:User)<-[:_RELATED]-(IMDB)-[:_RELATED]->(:User)-[:WATCHED]->(`The Big Short` {`Release Date`: 2015, `Produced by`: "PARAMOUNT"})-[:GENRE]->(),
()<-[:GENRE]-(From {`Release Date`: 2022, `Produced by`: "MGM+"})<-[:WATCHED]-(:User)<-[:_RELATED]-(IMDB)-[:_RELATED]->(:User)-[:WATCHED]->(Costantine {`Release Date`: 2005, `Produced by`: "WARNER BROS"})-[:GENRE]->(),
(`Brad Bird`)-[:DIRECTED_BY]->(`The Incredibles` {`Release Date`: 2004, `Produced by`: "DISNEY PIXAR"})<-[:ACTED_BY]-()<-[:STARRING]-(`The Incredibles`)<-[:WATCHED]-(:User)<-[:_RELATED]-(IMDB)-[:_RELATED]->(:User)-[:WATCHED]->(`The Leftovers` {`Release Date`: 2014, `Season Finale`: 2017, `Produced by`: "HBO"})-[:CREATED_BY]->()-[:CREATOR]->(`The Leftovers`)<-[:ACTED_BY]-(`Justin Theroux`),
(`Justin Theroux`)<-[:STARRING]-(`The Leftovers`)-[:GENRE]->(),
()<-[:GENRE]-(`The Pitt`)-[:CREATED_BY]->(`R. Scott Gemmill`),
()<-[:GENRE]-(`Chicago PD`)-[:CREATED_BY]->(`Michael Brandt`),
(`Danny Boyle`)<-[:DIRECTED_BY]-(`28 Days`)-[:GENRE]->(),
(`Dan Erickison`)<-[:CREATOR]-(Severance)-[:STARRING]->()-[:ACTED_BY]->(Severance)<-[:CREATED_BY]-(`Dan Erickison`),
(`The Big Short`)<-[:ACTED_BY]-()<-[:STARRING]-(`The Big Short`)-[:DIRECTED_BY]->()-[:DIRECTED]->(`The Big Short`),
(`HP The Goblet of Fire`)<-[:ACTED_BY]-()<-[:STARRING]-(`HP The Goblet of Fire`)-[:DRECTED_BY]->()-[:DIRECTED]->(`HP The Goblet of Fire`),
(Costantine)<-[:ACTED_BY]-()<-[:STARRING]-(Costantine)-[:DIRECTED_BY]->()-[:DRIRECTD]->(Costantine),
(From)<-[:ACTED_BY]-()<-[:STARRING]-(From)-[:CREATED_BY]->()-[:CREATOR]->(From),
(`Brad Bird`)<-[:DIRECTED]-(`The Incredibles`)-[:GENRE]->()


