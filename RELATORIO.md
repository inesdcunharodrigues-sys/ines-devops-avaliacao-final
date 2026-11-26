# Relatorio de evidencias - Trabalho Pratico Integrador 01-06

Nome: Inês da Cunha Rodrigues   Data: 26/11/2026
URL do repositorio Git: ____________________________

## E01 - Ambiente (1 valor)
Comandos e versoes observadas:

## E01 - Ambiente (1 valor)

Comandos e versões observadas:

- `docker --version`: Docker version 29.9.2, build a82e528
- `docker compose version`: Docker Compose version v5.6.1
- `git --version`: git version 2.56.1.windows.1
- `docker info`: Server Version 29.9.2, Context desktop-linux.

Identificação dos componentes do projeto:

- `app.py`: código da API FastAPI.
- `tests/test_app.py`: testes automatizados da API.
- `compose.yaml`: configuração dos serviços Docker.
- `Jenkinsfile`: configuração da pipeline de integração contínua.

Conclusão:
As ferramentas necessárias encontram-se instaladas e o daemon Docker responde corretamente. O ambiente está operacional e preparado para a realização dos exercícios.
________________________________________________________________________________________________________

## E02 - Dockerfile e container (3 valores)

### Comandos executados

- `docker build -t natixis-support:1.0 .`
- `docker run -d --name tp-api -p 127.0.0.1:18080:8000 natixis-support:1.0`
- `docker ps`
- `curl.exe http://127.0.0.1:18080/health`
- `docker logs --tail 15 tp-api`
- `docker exec tp-api id`
- `docker rm -f tp-api`

### Resultados obtidos

- Tag da imagem: `natixis-support:1.0`
- Construção da imagem: `12/12 FINISHED`
- Nome do container: `tp-api`
- Estado do container: `Up`
- Porta do host: 18080
- Porta do container: 8000
- Mapeamento: `127.0.0.1:18080->8000/tcp`

Resposta do endpoint /health:

`{"status":"ok","service":"support-api","version":"1.0"}`

Linhas relevantes dos logs:

- `Application startup complete.`
- `Uvicorn running on http://0.0.0.0:8000`
- `GET /health HTTP/1.1" 200 OK`

Utilizador efetivo do container:

`uid=1000(ines) gid=1000(ines) groups=1000(ines)`

Remoção do container: `tp-api`

### Conclusão

A imagem foi construída com sucesso e a API respondeu com HTTP 200 OK. Foi confirmada a execução com o utilizador não privilegiado ines e foram excluídos ficheiros desnecessários através do .dockerignore. Após a validação, o container de teste foi removido, mantendo a imagem disponível.

______________________________________________________________________________________________

## E03 - Compose, DNS, healthcheck e volume (4 valores)
Resultado de docker compose config; health; teste checker -> api; contador antes/depois da recriacao:
Validação da configuração do Compose:

Comando executado:
`docker compose config --quiet`

Resultado:
O comando terminou sem apresentar erros, confirma  que a configuração do ficheiro compose.yaml é válida.

Construção da imagem e arranque do serviço:

Comando executado:
`docker compose up -d --build`

Resultados:
- Image natixis-support:local - Built
- Network natixis-integrador_default - Created
- Volume natixis-integrador_app-data - Created
- Container natixis-integrador-api-1 - Started

A imagem foi construída com sucesso, tendo sido criados a rede e o volume necessários para o funcionamento do serviço API.
Verificação do estado do serviço:

Comando executado:
`docker compose ps`

Resultados:
- Container: natixis-integrador-api-1
- Serviço: api
- Estado: Up (healthy)
- Portas: 127.0.0.1:18080->8000/tcp

O estado healthy confirma que o healthcheck está a funcionar e que a API responde corretamente.
Teste de comunicação DNS entre serviços:

Comando executado:
`docker compose --profile diagnostico run --rm checker -fsS http://api:8000/health`

Resultado:
`{"status":"ok","service":"support-api-integrador","version":"1.0"}`

O serviço checker aguardou pelo estado healthy da API e comunicou com esta através do nome api e da porta interna 8000, utilizando o DNS interno do Docker.

Consulta do valor inicial do contador:

Comando executado:
`curl.exe http://127.0.0.1:18080/visits`

Resultado: visits = 0
Incremento do contador de visitas:

Comando executado:
`curl.exe -X POST http://127.0.0.1:18080/visits`

Resultado: visits = 1

O pedido POST incrementou o contador de visitas de 0 para 1.
Confirmação do contador antes da recriação:

Comando executado:
`curl.exe http://127.0.0.1:18080/visits`

Resultado: visits = 1

Recriação do container:

Comando executado:
`docker compose up -d --force-recreate`

Resultado:
`Container natixis-integrador-api-1 Started`

O container foi recriado sem eliminar o volume app-data.

Verificação do estado após a recriação:

Comando executado:
`docker compose ps`

Resultado:
- Container: natixis-integrador-api-1
- Estado: Up (healthy)
- Portas: 127.0.0.1:18080->8000/tcp

Após a recriação do container, o serviço mantém-se operacional e o healthcheck continua a funcionar corretamente.

Verificação da persistência dos dados:

Comando executado:
`curl.exe http://127.0.0.1:18080/visits`

Resultado após a recriação: visits = 1

Conclusão:
A configuração do Compose foi validada, o healthcheck funcionou corretamente e a comunicação entre serviços
através do DNS interno foi bem-sucedida. O contador manteve o valor 1 após a recriação do container, uma
vez que os dados estão armazenados no volume nomeado app-data, independente do ciclo de vida do container.

_____________________________________________________________________________________________________________________
## E04 - Incidente Docker (3 valores)
Sintoma, comandos de investigacao, causa-raiz, alteracao realizada, prova da recuperacao e contador preservado:
Aplicação do incidente:

Comando executado:
`docker compose -f compose.yaml -f incidente.yaml up -d --force-recreate`

Resultado:
`Container natixis-integrador-api-1 Started`

O container foi recriado com a configuração defeituosa disponibilizada para a simulação do incidente.
Sintoma identificado:

Comando executado:
`docker compose -f compose.yaml -f incidente.yaml ps`

Resultados:
- Estado do container: Up (unhealthy)
- Portas: 127.0.0.1:18080->8000/tcp

O container encontra-se em execução, mas falha na verificação de saúde da API.

Diagnóstico através dos logs:

Comando executado:
`docker compose -f compose.yaml -f incidente.yaml logs --tail 30 api`

Linha relevante:
`Uvicorn running on http://0.0.0.0:8001`

Os logs mostram que a aplicação arrancou corretamente,mas está a escutar na porta 8001, em vez da porta 8000 prevista na configuração base.
Causa-raiz do incidente:

Comando executado:
`docker compose -f compose.yaml -f incidente.yaml config`

Resultados relevantes:
- Porta de execução da API: 8001
- Porta interna do healthcheck: 8000
- Porta de destino do mapeamento: 8000
- Porta publicada no host: 18080

A configuração do incidente alterou a porta de execução da API para 8001, mantendo o healthcheck e o mapeamento
de portas direcionados para a porta 8000. Esta incompatibilidade provoca a falha de comunicação e o estado unhealthy do container.

Correção do incidente:

Comando executado:
`docker compose up -d --force-recreate`

A correção consistiu em regressar à configuração base, sem aplicar o ficheiro incidente.yaml, recriando o
container com a configuração original da porta 8000 e sem eliminar o volume app-data.
Validação da recuperação do container:

Comando executado:
`docker compose ps`

Resultados:
- Estado: Up (healthy)
- Portas: 127.0.0.1:18080->8000/tcp

Após a reposição da configuração base, o container
voltou ao estado healthy, confirmando a recuperação
do serviço.
Validação do funcionamento da API:

Comando executado:
`curl.exe http://127.0.0.1:18080/health`

Resultado:
`{"status":"ok","service":"support-api-integrador","version":"1.0"}`

A API voltou a responder corretamente após a correção do incidente, confirmando a recuperação do serviço.

Verificação da preservação dos dados:

Comando executado:
`curl.exe http://127.0.0.1:18080/visits`

Resultado: visits = 1

Conclusão:
A causa-raiz do incidente foi a incompatibilidade entre
a porta de execução da API e a porta configurada no
Compose e no healthcheck. A reposição da configuração
base permitiu recuperar o serviço, mantendo o contador
de visitas graças à utilização do volume app-data.


______________________________________________________________________________________________________________________________

## E05 - Git (3 valores)
Branch, hashes de commits, merge e tag v1.0.0:

Verificação do .gitignore:

O ficheiro .gitignore já contém as exclusões necessárias
para impedir a inclusão de ambientes virtuais, caches,
ficheiros .env e logs no repositório Git.
Não foi necessário realizar alterações.

Inicialização do repositório Git:

Comandos executados:
- `git status`
- `git init`

Resultado:
`Initialized empty Git repository`

Após confirmar que a pasta ainda não continha um
repositório Git, foi realizada a sua inicialização
para permitir o controlo de versões do projeto.






## E06 - Jenkins SUCCESS (4 valores)
URL/numero do build, etapas e identificador da imagem construida:

## E07 - Jenkins FAILURE e recuperacao (2 valores)
Build FAILURE, etapa que falhou e excerto relevante do log; build SUCCESS apos correcao:

## Verificacao final
[ ] Dockerfile [ ] compose.yaml [ ] app.py [ ] tests/ [ ] Jenkinsfile
[ ] Historico Git [ ] Tag v1.0.0 [ ] Evidencias E01-E07
