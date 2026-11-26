# Relatorio de evidencias - Trabalho Pratico Integrador 01-06

Nome: Inês da Cunha Rodrigues   Data: 26/11/2026
URL do repositorio Git: https://github.com/inesdcunharodrigues-sys/ines-devops-avaliacao-final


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

Preparação e criação do primeiro commit:

Comandos executados:
- `git branch -M main`
- `git add .`
- `git commit -m "feat: ambiente integrador funcional"`

Foi necessário configurar a identidade do autor
(Ines) localmente no repositório através do git config.

Resultado:
`[main (root-commit) c6fcb3e] feat: ambiente integrador funcional`

Hash do primeiro commit: c6fcb3e

Foi criada a primeira versão funcional do projeto
na branch principal main.


Criação da branch de correção:

Comando executado:
`git switch -c fix/health-info`

Resultado:
`Switched to a new branch 'fix/health-info'`

Foi criada uma branch de correção para desenvolver
e testar alterações à API sem modificar diretamente
a branch principal main.
Alteração da API e validação dos testes:

- app.py: adicionado o campo "team": "support"
  à resposta do endpoint /health.
- tests/test_app.py: adicionada a asserção
  correspondente no teste test_health.

Comandos executados:
- `python -m venv .venv`
- `.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt`
- `.\.venv\Scripts\python.exe -m pytest -q`

Resultado:
`2 passed, 1 warning in 1.79s`

Os dois testes automatizados passaram com sucesso,
confirmando que a alteração à API não comprometeu
o funcionamento da aplicação.


Commit da correção:

Comandos executados:
- `git add app.py tests/test_app.py`
- `git commit -m "fix: acrescentar identificacao no health"`

Resultado:
`[fix/health-info ad8ce45] fix: acrescentar identificacao no health`

Hash do commit da correção: ad8ce45

As alterações à API e ao teste automatizado foram
registadas na branch fix/health-info.

Integração da branch de correção:

Comandos executados:
- `git switch main`
- `git merge fix/health-info`

Resultado:
- `Updating c6fcb3e..ad8ce45`
- `Fast-forward`
- `2 files changed, 3 insertions(+), 2 deletions(-)`

A branch fix/health-info foi integrada na branch
principal main através de um merge fast-forward,
sem conflitos.

Criação da tag e validação do histórico Git:

Comandos executados:
- `git tag -a v1.0.0 -m "Release integrador 1.0.0"`
- `git log --oneline --graph --decorate -6`

Resultado:
* ad8ce45 (HEAD -> main, tag: v1.0.0, fix/health-info) fix: acrescentar identificacao no health
* c6fcb3e feat: ambiente integrador funcional

A tag anotada v1.0.0 foi criada com sucesso.
O histórico Git confirma a integração da branch
fix/health-info na branch principal main e a
identificação da versão funcional da aplicação.

Publicação no repositório remoto:

Comandos executados:
- `git remote add origin` (com o URL do repositório)
- `git remote -v`
- `git ls-files`
- `git push -u origin main`

Resultado:
- `main -> main`
- `branch 'main' set up to track 'origin/main'.`

A branch principal main foi publicada com sucesso
no repositório remoto GitHub.
Publicação da tag:

Comando executado:
`git push origin v1.0.0`

Resultado:
`[new tag] v1.0.0 -> v1.0.0`

A tag anotada v1.0.0 foi publicada com sucesso no
repositório remoto, permitindo identificar a versão
funcional da aplicação.

Conclusão:
Foi realizado o controlo de versões da aplicação,
com criação de uma branch de correção, validação dos
testes, integração na branch principal e publicação
do histórico e da tag no GitHub.


________________________________________________________________________________________________________-

## E06 - Jenkins SUCCESS (4 valores)
URL/numero do build, etapas e identificador da imagem construida:
Configuração da pipeline Jenkins:

O Jenkinsfile foi completado com as três etapas
previstas no enunciado:

- Checkout: obtenção do código do repositório Git.
- Tests: criação do ambiente virtual, instalação
  das dependências e execução dos testes automatizados.
- Docker Build: construção da imagem Docker com uma
  tag associada ao número do build e verificação
  do identificador da imagem.

Comandos executados:
- `git add Jenkinsfile`
- `git commit -m "feat: configurar pipeline Jenkins"`

Resultado:
`[main 85644d7] feat: configurar pipeline Jenkins`

Hash do commit: 85644d7

Publicação do Jenkinsfile:

Comando executado:
`git push origin main`

Resultado:
`ad8ce45..85644d7 main -> main`

O Jenkinsfile atualizado foi publicado com sucesso
no repositório remoto, ficando disponível para
a execução da pipeline Jenkins.

Configuração do Job Jenkins:

- Nome: ines-devops-avaliacao-final
- Tipo: Pipeline script from SCM
- SCM: Git
- Branch: */main
- Script Path: Jenkinsfile
- Agente Linux: ci-python-docker

Foi reutilizada a infraestrutura Jenkins da ficha
anterior, tendo sido criado um novo Job exclusivamente
para a avaliação final.

A pipeline foi configurada para obter o Jenkinsfile
diretamente do repositório remoto GitHub.

Diagnóstico e correção da infraestrutura Jenkins:

Na primeira execução (build #1), as etapas Checkout
e Tests foram concluídas com sucesso, mas a etapa
Docker Build falhou com o erro "docker: not found"
e código de saída 127.

Após investigação, verificou-se que o pacote
docker.io estava instalado, mas o docker-cli
não estava disponível no agente.

A correção consistiu em adicionar o pacote
docker-cli ao Dockerfile.agent da infraestrutura
Jenkins, reconstruir a imagem e recriar o agente.

A validação através do comando docker version
confirmou a comunicação entre o cliente Docker
(26.1.5) e o motor Docker (28.5.2).

Execução bem-sucedida da pipeline:

Build: #2

URL:
http://localhost:8080/job/ines-devops-avaliacao-final/2/

Resultados das etapas:
- Checkout: SUCCESS
- Tests: SUCCESS
- Docker Build: SUCCESS

Tag da imagem: natixis-support:ci-2

Identificador da imagem:
sha256:96f51251d941ec47317650564620da2729a39034c3dd33d844d64d7e5391134a

Resultado final:
`Finished: SUCCESS`

Conclusão:
Após a correção da infraestrutura do agente Jenkins,
a pipeline executou com sucesso as três etapas,
confirmando a integração com o GitHub, a validação
dos testes automatizados e a construção da imagem Docker.

__________________________________________________________________________________________________


## E07 - Jenkins FAILURE e recuperacao (2 valores)
Build FAILURE, etapa que falhou e excerto relevante do log; build SUCCESS apos correcao:

Preparação da falha controlada:

Foi alterada temporariamente a asserção do teste
test_health, substituindo o estado esperado "ok"
por "offline", sem alterar o código da API.

Comandos executados:
- `git add tests/test_app.py`
- `git commit -m "test: simular falha controlada no health"`

Resultado:
`[main d506111] test: simular falha controlada no health`

Hash do commit: d506111

Publicação da falha controlada:

Comando executado:
`git push origin main`

O commit com a alteração temporária do teste
foi publicado no repositório remoto, ficando
disponível para a próxima execução da pipeline.

Resultado:
`85644d7..d506111 main -> main`

Execução da falha controlada:

Build: #3

URL:
http://localhost:8080/job/ines-devops-avaliacao-final/3/

Resultados das etapas:
- Checkout: SUCCESS
- Tests: FAILURE
- Docker Build: SKIPPED

Excertos relevantes dos logs:
- `AssertionError: assert 'ok' == 'offline'`
- `1 failed, 1 passed, 1 warning in 1.01s`
- `Stage "Docker Build" skipped due to earlier failure(s)`
- `ERROR: script returned exit code 1`
- `Finished: FAILURE`

A pipeline identificou a falha intencional no teste
test_health e impediu a construção da imagem Docker,
demonstrando a importância dos testes automatizados
no processo de integração contínua.

Correção da falha controlada:

Foi reposta a asserção correta no teste test_health,
substituindo o estado esperado "offline" por "ok".

Comandos executados:
- `git add tests/test_app.py`
- `git commit -m "fix: repor teste health correto"`

Resultado:
`[main b185a21] fix: repor teste health correto`

Hash do commit da correção: b185a21

A correção foi registada no Git, preservando o
histórico da falha controlada.

Publicação da correção:

Comando executado:
`git push origin main`

Resultado:
`d506111..b185a21 main -> main`

O commit com a correção do teste foi publicado
com sucesso no repositório remoto, ficando
disponível para uma nova execução da pipeline.

Validação da recuperação da pipeline:

Build: #4

URL:
http://localhost:8080/job/ines-devops-avaliacao-final/4/

Resultados das etapas:
- Checkout: SUCCESS
- Tests: SUCCESS
- Docker Build: SUCCESS

Tag da imagem: natixis-support:ci-4

Resultado final:
`Finished: SUCCESS`

Conclusão:
A reposição da asserção correta permitiu recuperar
a pipeline de integração contínua. Ficou demonstrado
que a pipeline impede a construção da imagem quando
os testes falham e retoma o funcionamento após a
correção, mantendo o histórico dos builds e commits.

_______________________________________________________________________________________________
## Verificacao final
[X ] Dockerfile [X ] compose.yaml [ X] app.py [ X] tests/ [ X] Jenkinsfile
[ X] Historico Git [X ] Tag v1.0.0 [X ] Evidencias E01-E07
