# Movies Battle

O perfil `postgres` usa `ddl-auto=create`. A inicialização pode recriar o esquema. Prepare uma instância descartável de PostgreSQL e configure a conexão de teste no ambiente antes de executar `sh mvnw test`.

A rodada é tratada em `src/main/java/br/com/fernando/moviesbattle/api/PartidaResource.java`. Use filmes fictícios para comparar o encerramento manual com a perda da última vida. Observe o placar, o ranking persistido e o resultado de uma tentativa de jogar outra rodada.

**Alcance e reversão** — a pontuação pode sobreviver à requisição que encerrou a partida. Para comparar revisões, restaure o conjunto inicial de dados de teste junto com a versão anterior da aplicação.
