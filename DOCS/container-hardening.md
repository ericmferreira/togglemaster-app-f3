# Sanitização das imagens — ToggleMaster Fase 3

**Data:** 04/12/2026  
**Escopo:** cinco microserviços do repositório `togglemaster-app-f3`.

## Contexto e objetivo

Após a implementação das verificações de segurança na pipeline, ficou evidente que apenas construir os containers não era suficiente. As imagens herdadas continham vulnerabilidades em componentes do sistema operacional, bibliotecas Python e no próprio compilador/biblioteca padrão Go. A estratégia foi trabalhar localmente, um serviço de cada vez, para compreender a origem de cada achado antes de alterar a pipeline novamente. O objetivo não foi simplesmente obter um indicador verde, mas reduzir a exposição, manter a rastreabilidade e preservar o código da aplicação fornecida pelo desafio.

O procedimento adotado consistiu em construir uma baseline, executar o Trivy sem exceções, revisar os Dockerfiles e dependências, reconstruir e comparar os resultados. As mudanças de compatibilidade dos serviços Go foram realizadas apenas dentro do estágio builder; os arquivos Go e manifests originais não devem ser modificados no repositório. Nos serviços Python foram atualizadas as dependências declaradas, sem alteração da lógica dos arquivos `app.py`.

## Resultados observados

Os números abaixo foram recalculados a partir dos relatórios JSON completos disponíveis, usando o campo `ArtifactName` para identificar cada imagem. As contagens representam ocorrências HIGH e CRITICAL por componente, não CVEs únicas. O tamanho é o campo `Metadata.Size` do Trivy em MB decimais; não é o tamanho comprimido no ECR.

| Serviço | Versão analisada | HIGH antes → depois | CRITICAL antes → depois | Total antes → depois | Redução | MB antes → depois |
|---|---|---:|---:|---:|---:|---:|
| Analytics (original) | V4 | 230 → 47 | 6 → 0 | 236 → 47 | 80,08% | 345,98 → 212,02 |
| Analytics (baseline reconstruída) | V4 | 61 → 47 | 0 → 0 | 61 → 47 | 22,95% | 246,41 → 212,02 |
| Auth | V2 | 42 → 1 | 1 → 0 | 43 → 1 | 97,67% | 17,52 → 12,86 |
| Evaluation | V2 | 28 → 0 | 1 → 0 | 29 → 0 | 100,00% | 21,83 → 17,65 |
| Flag | V1 | 140 → 47 | 6 → 0 | 146 → 47 | 67,81% | 197,94 → 154,03 |
| Targeting | V1 | 144 → 47 | 6 → 0 | 150 → 47 | 68,67% | 201,12 → 154,03 |

A baseline reconstruída do Analytics não é equivalente à primeira imagem `latest`: houve atualização de componentes entre as duas medições. As duas referências são mantidas para evitar atribuir toda a redução a uma única mudança. A V5 não possui relatório anexado: os números da V4 não são automaticamente atribuídos à V5. As imagens Alpine 3.20.10 originais dos serviços Go foram identificadas como fora de suporte pelo scanner, o que também limita a cobertura da baseline.

## Evolução por serviço

### Analytics — Python, porta 8005

O primeiro serviço foi utilizado para compreender a interação entre dependências da aplicação, ferramentas de instalação e pacotes do sistema. A imagem original registrou 236 ocorrências; a baseline reconstruída registrou 61. A sequência de versões permitiu isolar os efeitos das alterações: V1 52, V2 50, V3 49 e V4 47 ocorrências. Na V1 foram reduzidos os achados do sistema operacional; nas versões seguintes, a revisão de setuptools e pip permitiu eliminar achados ligados ao ambiente de instalação. A versão V3 ainda apresentava duas ocorrências (Flask e Werkzeug). A V4 atualizou Flask para 3.1.3 e Werkzeug para 3.1.9, mantendo Gunicorn 23.0.0, python-dotenv 0.21.0 e boto3 1.43.114. O relatório V4 não contém achados HIGH/CRITICAL de dependências Python.

O padrão multi-stage utiliza Python 3.12 sobre Debian Trixie, ambiente virtual em `/app/venv`, atualização dos pacotes do runtime e remoção das ferramentas de instalação do ambiente virtual após `pip check`. A remoção do pip/setuptools do venv não significa necessariamente ausência dessas ferramentas na instalação Python global da imagem-base. O `wget` e o `libpq5` foram retirados do runtime por não serem necessários à lógica do worker. Foi reportado gate local V4 aprovado com 47 ocorrências suprimidas.

Na V5, a intervenção foi restrita à identidade do usuário e à remoção da alteração recursiva de propriedade. O usuário `appuser` passou a ser criado com UID/GID 10001 e a diretiva final passou a ser `USER 10001:10001`. Uma primeira inspeção ainda retornou `appuser`, indicando que o metadado da imagem ainda utilizava o nome; após correção/rebuild o responsável confirmou a resolução. Não se presume alteração do `COPY . .` nesta versão, pois o escopo final solicitado foi somente a identidade. Revisar `.dockerignore` ou cópia seletiva posteriormente para impedir inclusão de arquivos locais, inclusive `.env` e relatórios. Nenhuma nova alteração de dependências ou whitelist foi planejada na V5.

### Auth — Go, porta 8001

A primeira intervenção substituiu o builder Go antigo por `golang:1.27-alpine` e o runtime Alpine por `gcr.io/distroless/static-debian13:nonroot`. O binário é compilado com `CGO_ENABLED=0`, `GOOS=linux`, `-mod=readonly` e `-ldflags="-s -w"`; somente o executável é transferido ao runtime, com `USER 65532:65532`. O relatório V1 reduziu 43 ocorrências para 15, eliminando as ocorrências HIGH/CRITICAL da stdlib e do sistema operacional reconhecidas pelo scanner.

A compilação depende de ajustes internos ao builder: remover a entrada incorreta `github.com/jackc/pgx/v4/stdlib` do go.mod, remover imports não utilizados em handlers.go, key.go e main.go e transformar o import do driver PostgreSQL em blank import para registrar o driver utilizado pelo `database/sql`. Esses ajustes não devem ser persistidos nos arquivos Go originais. A resolução usa `go mod tidy`, `go mod download` e `go mod verify`; a V2 acrescentou `go get golang.org/x/crypto@v0.55.0 golang.org/x/text@v0.41.0` antes da resolução final. O relatório V2 registra Go 1.27.4 e apenas uma ocorrência HIGH, sem correção indicada: CVE-2026-32286 em `github.com/jackc/pgproto3/v2@v2.3.3`.

Foi adotada exceção temporária específica ao módulo e à CVE. A justificativa considera a dependência de servidor PostgreSQL malicioso ou comprometido e a arquitetura com RDS privado e acesso restrito; isso reduz a exposição, mas não elimina o risco. A migração para outra geração do driver pode demandar alterações de código, fora do escopo atual. O gate local V2 retornou zero conforme informado pelo responsável.

### Evaluation — Go, porta 8004

O padrão do Auth foi reaproveitado, sem atualizar bibliotecas externas desnecessariamente. O builder preserva o patch existente que substitui o import não utilizado `context` por `os` em `evaluator.go`, necessário às chamadas `os.Getenv`. A correção ocorre somente no ambiente de compilação. O runtime utiliza Distroless Debian 13 e UID/GID 65532. A V1 registra Go 1.27.4 e mantém AWS SDK Go v1.51.10, go-redis/v8 v8.11.5 e godotenv v1.5.1. O resultado foi zero HIGH/CRITICAL no relatório e exit code zero informado, sem necessidade de exceção. A ausência desses achados não valida o comportamento do SDK ou a comunicação Redis/SQS.

#### V2 — Remediação das dependências transitivas de build e teste

Após o push de documentação (`ceca02e`), a CI apresentou uma falha de build no Evaluation: o Dockerfile versionado utilizava Python e tentava copiar `requirements.txt` e `app.py`. A restauração do Dockerfile Go resolveu o build conforme confirmação do responsável. A falha de SCA persistiu, independentemente do scan da imagem final.

O Trivy filesystem (`trivy fs evaluation-service`) identificou nove ocorrências HIGH no módulo `golang.org/x/net v0.21.0`; o mesmo resultado foi reproduzido localmente. O comando `go mod why -m golang.org/x/net` demonstrou a cadeia `evaluation-service → github.com/go-redis/redis/v8 → github.com/go-redis/redis/v8.test → github.com/onsi/gomega → github.com/onsi/gomega/matchers → golang.org/x/net/html/charset`. O `go version -m /app/server` não listou `x/net` no binário V1. O módulo permanecia no manifesto mesmo após `go mod tidy`, por fazer parte do grafo de dependências de testes. A ausência no binário não torna o risco no ambiente de desenvolvimento inexistente.

Para evitar exceções para vulnerabilidades corrigíveis e preservar os arquivos originais, foi incluída a atualização exclusivamente no builder:

```dockerfile
RUN go mod tidy && \
    go get golang.org/x/net@v0.62.0 && \
    go mod tidy && \
    go mod download && \
    go mod verify
```

A versão 0.62.0 corresponde à maior versão corretiva indicada no relatório SCA fornecido. A resolução pode atualizar outros módulos transitivos; não se presume que o grafo inteiro permaneça idêntico. Nenhum `go.mod`, `go.sum` ou arquivo Go original precisa ser alterado no repositório.

| Validação | V1 | V2 |
|---|---|---|
| SCA do manifesto original | 9 HIGH | 9 HIGH (manifesto preservado) |
| SCA dos manifests tratados | 9 HIGH esperados pelo módulo presente | 0 HIGH/CRITICAL; exit 0 |
| Scan da imagem final | 0 HIGH/CRITICAL | 0 HIGH/CRITICAL; exit 0 informado |
| Tamanho da imagem | 17.651.200 bytes | 17.651.200 bytes |

O SCA V2 foi realizado copiando `go.mod` e `go.sum` de um container criado a partir do estágio `builder` para `%TEMP%/evaluation-sca-v2`, e executando `trivy fs --scanners vuln --severity HIGH,CRITICAL --exit-code 1` nesse diretório. A imagem completa foi construída separadamente. O JSON V2 confirma Debian 13.8 (6 pacotes), binário Go 1.27.4, os mesmos seis módulos externos incorporados ao executável, UID/GID 65532:65532, porta 8004 e zero achados no filtro HIGH/CRITICAL. Não há necessidade de whitelist no Evaluation.

O diretório temporário e a imagem intermediária do builder podem ser removidos após a coleta das evidências. O build completo recria o estágio quando necessário, e o runtime recebe apenas `/app/server`. A prova de conceito não altera a arquitetura do microserviço e não comprova homologação funcional com Redis, SQS e os demais serviços. A adaptação do SCA na CI permanece pendente: analisar os manifests originais para auditoria e os tratados para o gate, garantir que correspondam ao mesmo build de produção e que falhas bloqueiem a publicação. A política deve considerar também as dependências de teste e as exceções específicas do Auth, sem desabilitar o SCA globalmente.

### Flag e Targeting — Python, portas 8002 e 8003

Os dois serviços possuem as mesmas dependências diretas originais e utilizam Flask, requests e psycopg2 para comunicação com Auth e PostgreSQL. A experiência do Analytics permitiu aplicar um padrão comum desde a V1: Python 3.12 Trixie, atualização APT no runtime, venv isolado, `pip check`, remoção das ferramentas de instalação do venv, código e dependências sem propriedade atribuída ao usuário da aplicação e `USER 10001:10001`. Foi mantido apenas `COPY app.py .` no runtime. Os scripts SQL continuam no repositório e devem ser executados durante a preparação dos bancos, não dependem de estar dentro da imagem da aplicação.

| Dependência | Original | V1 adotada |
|---|---|---|
| Flask | 2.2.2 | 3.1.3 |
| Werkzeug | transitiva/2.2.3 | 3.1.9 |
| psycopg2-binary | 2.9.5 | 2.9.10 |
| Gunicorn | 20.1.0 | 23.0.0 |
| python-dotenv | 0.21.0 | 0.21.0 |
| requests | 2.28.1 | 2.32.5 |
| urllib3 | transitiva/1.26.20 | 2.8.0 |

A atualização do psycopg2-binary foi escolhida por compatibilidade com Python 3.12; a atualização de requests permite a família 2.x do urllib3. O `libpq5` foi removido do runtime considerando as bibliotecas fornecidas pelo wheel, e curl/wget foram retirados por não serem necessários à execução da aplicação. O Flag passou na importação das bibliotecas como usuário não privilegiado. Para o Targeting, o relatório confirma a configuração de usuário, mas o resultado do teste de imports não foi fornecido. A conexão real, a serialização JSON e a lógica de autorização ainda precisam ser validadas. Ambos os relatórios V1 apresentam 47 ocorrências HIGH do Debian e zero ocorrências HIGH/CRITICAL Python. A reutilização da política de exceções foi indicada após comparação dos relatórios; confirmar os gates finais nos logs.

## Exceções e risco residual

A comparação dos JSONs de Analytics V4, Flag V1 e Targeting V1 confirma igualdade de CVE, pacote, versão instalada, severidade, status e versão corretiva. São 11 CVEs distintas, 47 ocorrências por imagem, 46 `affected` e uma `fix_deferred`; nenhuma possui `FixedVersion` preenchido no scan.

| CVE | Pacotes Debian afetados | Ocorrências | Status |
|---|---|---:|---|
| CVE-2025-69720 | libncursesw6, libtinfo6, ncurses-base, ncurses-bin | 4 | affected |
| CVE-2026-119373 | libsqlite3-0 | 1 | affected |
| CVE-2026-119374 | libsqlite3-0 | 1 | affected |
| CVE-2026-119379 | libsqlite3-0 | 1 | affected |
| CVE-2026-16742 | libsystemd0, libudev1 | 2 | affected |
| CVE-2026-54369 | libacl1 | 1 | affected |
| CVE-2026-76642 | bsdutils, libblkid1, liblastlog2-2, libmount1, libsmartcols1, libuuid1, login, mount, util-linux | 9 | affected |
| CVE-2026-78408 | bsdutils, libblkid1, liblastlog2-2, libmount1, libsmartcols1, libuuid1, login, mount, util-linux | 9 | affected |
| CVE-2026-78409 | bsdutils, libblkid1, liblastlog2-2, libmount1, libsmartcols1, libuuid1, login, mount, util-linux | 9 | affected |
| CVE-2026-78410 | bsdutils, libblkid1, liblastlog2-2, libmount1, libsmartcols1, libuuid1, login, mount, util-linux | 9 | affected |
| CVE-2026-9538 | perl-base | 1 | fix_deferred |

As exceções são locais a cada serviço (`.trivyignore.yaml`), delimitadas por CVE e PURL, com expiração proposta em 28/02/2027 e justificativa textual. Não utilizar `--ignore-unfixed` global. A ausência de uma versão corrigida no scanner não demonstra ausência de explorabilidade. É necessária revisão do risco e retirada das exceções quando houver correção, mudança de contexto ou expiração. A aprovação formal do risco e a análise individual de explorabilidade não estão demonstradas. Os arquivos finais de whitelist não foram anexados para inspeção; o registro descreve a política adotada na sessão.

## Integração com a CI

O desenho mantém dois scans de imagem: SARIF com todas as severidades e sem exceções de gate, seguido de SBOM CycloneDX e gate HIGH/CRITICAL. A adaptação proposta para `.github/workflows/service-pipeline.yaml` utiliza Trivy CLI, com `--ignorefile` explícito por serviço (ou `/dev/null` quando ausente), `--show-suppressed`, `--ignore-unfixed=false`, `--exit-code 1` e `--image-src docker`. A imagem analisada deve ser a mesma que será publicada com a tag SHA. Não aplicar a whitelist de imagem automaticamente ao SCA filesystem. O workflow final não foi disponibilizado nesta sessão para conferir a implementação efetiva. O Trivy local é 0.77.0, enquanto a CI anterior registrava 0.70.0; verificar suporte à sintaxe YAML e à base de dados na execução real.

Exemplo de gate local, executado dentro do diretório do serviço, substituindo a tag pelo candidato efetivo:

```powershell
trivy image --image-src docker `
    --scanners vuln `
    --severity HIGH,CRITICAL `
    --ignorefile .trivyignore.yaml `
    --ignore-unfixed=false `
    --show-suppressed `
    --exit-code 1 `
    togglemaster/flag-service:sanitized-v1
$LASTEXITCODE
```

Para Evaluation, que não possui whitelist, omitir `--ignorefile` e garantir que não haja arquivo de exceção padrão no contexto. Os relatórios locais devem ficar fora do staging e da imagem. O `.gitignore` foi ajustado após identificação de arquivos de backup e JSONs adicionados por engano; seu conteúdo final não foi fornecido. O `.gitignore` não substitui `.dockerignore`.

## Limites das validações e próximos passos

O build prova que a imagem foi construída; a inspeção prova a configuração declarada do usuário; o teste de imports prova que as bibliotecas podem ser carregadas. O Trivy avalia os componentes reconhecidos pela sua base e configuração. Nenhuma dessas verificações comprova, isoladamente, que a aplicação funciona. A homologação utilizará dependências reais, sem mocks nem testes artificiais para fazer a pipeline passar.

- Reexecutar o scan bruto e o gate do Analytics V5, validar imports e identidade efetiva.
- Confirmar gates locais Flag/Targeting e teste de imports do Targeting, se ainda não registrados.
- Executar CI completa e verificar Gitleaks, Lint/Test, Horusec, SCA, Hadolint, SARIF, SBOM e gate de imagem separadamente; checar dependências entre jobs e bloqueio real de publicação. Os manifests Go originais continuam sujeitos a falhas de resolução e SCA, mesmo quando o builder gera uma imagem corrigida.
- Verificar reexecuções de tags imutáveis e comportamento de push ao ECR; não considerar publicação como homologação.
- Validar as probes HTTP nativas do Kubernetes e eventuais probes exec que dependiam de shell/curl/wget. Distroless não oferece shell convencional.
- Após provisionamento controlado do runtime, inicializar bancos e validar Auth (criação/validação de chave), Flag (CRUD e autorização), Targeting (regras JSON e autorização), Evaluation (decisão, cache Redis com TLS e envio SQS) e Analytics (consumo, gravação DynamoDB e remoção da mensagem após sucesso). Verificar credenciais reais por Pod Identity, logs, readiness e escalonamento KEDA.
- Registrar resultados da homologação, sem presumir equivalência funcional após atualização de versões principais.

## Evidências disponíveis

- Analytics (original): `auth-service-trivy.json` → `analytics-service-sanitized-v4.json`.
- Analytics (baseline reconstruída): `analytics-service-baseline.json` → `analytics-service-sanitized-v4.json`.
- Auth: `auth-service-trivy(1).json` → `auth-service-sanitized-v2.json`.
- Evaluation: `evaluation-service-baseline.json` → `evaluation-service-sanitized-v1.json` → `evaluation-service-sanitized-v2.json`.
- Flag: `flag-service-baseline.json` → `flag-service-sanitized-v1.json`.
- Targeting: `auth-service-trivy(3).json` → `targeting-service-sanitized-v1.json`.

Os relatórios intermediários `analytics-service-sanitized-v1.json` a `v3.json` e `auth-service-trivy(2).json` também fundamentam a evolução descrita. Não há JSON do Analytics V5. A execução CI pós-sanitização apresentou falhas, incluindo o SCA do Evaluation; os logs desse job foram fornecidos.
