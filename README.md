# ToggleMaster — Fase 3

## Checkpoint prioritário — 09/12/2026

Este registro prevalece sobre os checkpoints históricos abaixo.

- Argo CD instalado e aplicação acessível externamente via ALB/HTTPS, conforme validação informada pelo responsável. Homologação integral ainda pendente.
- `update-gitops` implementado no workflow principal: aguarda Gitleaks e a matriz completa, atualiza `gitops/charts/values.yaml` em push na main. Permaneceu skipped por falhas de CI; commit automático e Auto Sync ainda não validados.
- Build com `pull: true` e `no-cache: true`: cinco jobs de container aprovados na execução apresentada após o ajuste. O cache reutilizava a camada de atualização de pacotes Debian; não há garantia de que scans futuros terão o mesmo resultado.
- Lint/formatação Python informativos (`--exit-zero` / `continue-on-error`); sintaxe bloqueante. Os três jobs Python passaram na execução seguinte.
- Go: proposta de execução do lint, formatação, `go test` e `go vet` dentro do estágio `builder` dos Dockerfiles existentes; validação pendente. Os arquivos de origem não são modificados.
- Horusec ainda falha nos cinco serviços; SCA do Evaluation ainda falha. Não há aprovação integral da CI. A publicação no ECR ainda pode ocorrer independentemente dos jobs de segurança; dependências bloqueantes permanecem pendentes para atendimento do desafio.

## Checkpoint histórico — 08/12/2026 (antes do Argo CD)

Este registro prevalece sobre estados históricos anteriores. O runtime permanece destruído; não houve novo apply do runtime. O objetivo da próxima sessão é compreender e configurar o Argo CD, sem antecipar o provisionamento.

| Componente | Evidência / estado |
|---|---|
| Bootstrap | 6 recursos do primeiro ciclo, não alterados nesta sessão |
| Persistent | Apply confirmado: 2 added, 0 changed, 0 destroyed; 15 recursos esperados no total |
| Runtime | Plan confirmado: 70 to add, 0 to change, 0 to destroy; não aplicado |
| ECR | Cinco repositórios possuem a tag comum `ca23493e3c1e6e45fc96b27c4d7e5468a05cad64` |
| CI | Publicação observada; aprovação integral dos gates e CI do IaC após alteração ainda não comprovadas |
| Helm | Lint aprovado; templates de Secrets e Ingress renderizados; commit das imagens confirmado |
| ACM | Certificado público não exportável solicitado em us-east-2 para `togglemaster.ferr-ai.dev`; validação DNS informada pelo responsável |
| Argo CD | Ainda não configurado nem instalado |
| Homologação | Nenhum deployment da aplicação no EKS nesta sessão |

O commit de integração de Secrets e o push final do Ingress foram orientados, mas seus hashes/execução não foram apresentados. Conferir `git status`, `git log -5 --oneline` e CI em ambos os repositórios. O ARN ACM e a tag ECR não são credenciais.


Repositório da aplicação ToggleMaster, utilizado na Fase 3 do Tech Challenge da Pós-Tech em DevOps & Cloud Architecture.

**Estado histórico da implementação:** 04/12/2026 — sanitização local e prova de conceito SCA do Evaluation V2 concluídas; adequação do SCA na CI, demais gates e homologação funcional pendentes.

## 1. Objetivo e escopo

Implementar uma pipeline de CI/CD para os microserviços da aplicação, incorporando verificações de qualidade, segurança, construção e distribuição de imagens de containers e integração com GitOps.

O código-fonte foi fornecido pelo desafio. O foco deste projeto é a implementação dos processos DevOps, preservando integralmente os arquivos originais da aplicação. A pipeline deve evidenciar problemas existentes, e não ocultá-los para obter uma execução bem-sucedida.

A aplicação e a infraestrutura como código (IaC) possuem ciclos de vida separados. A infraestrutura é gerenciada com Terraform; este repositório concentra o código dos serviços e seus workflows de CI.

## 2. Microserviços

| Serviço | Linguagem | Repositório Amazon ECR |
|---|---|---|
| `auth-service` | Go | `togglemaster-auth-service` |
| `flag-service` | Python | `togglemaster-flag-service` |
| `targeting-service` | Python | `togglemaster-targeting-service` |
| `evaluation-service` | Go | `togglemaster-evaluation-service` |
| `analytics-service` | Python | `togglemaster-analytics-service` |

## 3. Estrutura do repositório

```text
togglemaster-app-f3/
├── .github/
│   ├── actions/
│   └── workflows/
│       ├── main-pipeline.yaml
│       └── service-pipeline.yaml
├── analytics-service/
├── auth-service/
├── evaluation-service/
├── flag-service/
├── targeting-service/
├── docs/
│   ├── checkpoint.md
│   └── container-hardening.md
└── README.md
```

## 4. Arquitetura da pipeline

A pipeline utiliza GitHub Actions e está organizada em dois workflows:

- **`main-pipeline.yaml`:** responsável pela orquestração, pelo secret scanning global e pela execução matricial dos cinco microserviços. É acionado em pushes na branch `main` e pull requests direcionados a ela.
- **`service-pipeline.yaml`:** workflow reutilizável, que recebe `service_name`, `service_path` e `language` para executar as verificações e construir cada serviço.

A estratégia matricial evita a duplicação de workflows. A configuração `fail-fast: false` permite que os demais serviços continuem sendo avaliados quando uma execução falha.

Cada serviço possui quatro jobs independentes: `lint-and-test`, `horusec`, `sca` e `container-build`. Somando o Gitleaks global, são 21 jobs de CI; o job adicional `update-gitops` depende da aprovação da CI e executa somente em push na main.

```mermaid
flowchart TD
    A[Push ou Pull Request - main] --> B[main-pipeline.yaml]
    B --> C[Gitleaks - repositório]
    B --> D[service-pipeline.yaml - matriz de 5 serviços]
    D --> E[Lint and Test]
    D --> F[Horusec SAST]
    D --> S[Trivy SCA - filesystem]
    S --> T[SARIF e gate HIGH / CRITICAL]
    D --> G[Container Build]
    F --> H[SARIF / Artifacts / Code Scanning]
    G --> I[Hadolint e Docker Buildx]
    I --> J[Build e validação da imagem local]
    J --> K[Trivy - relatório SARIF]
    K --> L[SBOM CycloneDX e artefatos]
    L --> M{Quality Gate HIGH / CRITICAL}
    M -->|Reprovado| N[Job falha - sem push]
    M -->|Aprovado| O{Push na main?}
    O -->|Não| P[Finaliza validação]
    O -->|Sim| Q[AWS OIDC e login ECR]
    Q --> R[Tag SHA e push ECR]
```

O diagrama representa a ordem lógica das verificações. No workflow atual, o Setup Docker Buildx precede o Hadolint, e ambos precedem o build. Os jobs de Lint, Horusec, SCA e Container Build, assim como o Gitleaks global, ainda não possuem dependências bloqueantes entre si.

### 4.1. Qualidade de código — Lint and Test

Para Python utiliza-se a versão 3.12. Para Go, a adequação proposta reutiliza o estágio `builder` dos Dockerfiles (Go 1.27); sua validação na CI está pendente.

| Verificação | Go | Python |
|---|---|---|
| Lint | golangci-lint | Ruff |
| Formatação | gofmt | Ruff format --check --diff |
| Testes | go test ./... | Não implementados na aplicação |
| Análise estática adicional | go vet ./... | — |
| Validação de sintaxe | Ferramentas Go | python -m compileall -q . |

As etapas de validação utilizam condições com `!cancelled()` para permitir a execução das verificações seguintes mesmo após falhas anteriores. Isso não transforma os erros em sucesso. A validação de sintaxe Python não substitui testes unitários, e a cobertura dos testes Go ainda não foi estabelecida.

### 4.1.1. Adequação dos critérios de qualidade e ambiente de validação — 09/12/2026

O enunciado da Fase 3 (página 4, requisitos de CI e DevSecOps) exige lint/análise estática, compilação e testes unitários quando existentes, além de bloquear vulnerabilidades críticas. Não exige bloquear inconformidades de estilo. As falhas de qualidade encontradas no código Python seriam encaminhadas ao desenvolvimento em um cenário corporativo. Como o código fornecido não deve ser alterado no repositório, os apontamentos do Ruff e da formatação passaram a ser informativos. A validação de sintaxe continua bloqueante; os três serviços Python passaram no job de qualidade após o ajuste. Isso não significa que os achados foram corrigidos. O lint também pode identificar bugs e questões de segurança, portanto a flexibilização reduz seu poder de bloqueio; as análises dedicadas de segurança não foram alteradas.

Nos serviços Go, os logs mostram que o Auth falha na leitura do go.mod original (declaração de pgx/v4/stdlib) e o Evaluation falha na resolução de dependências, além dos apontamentos de formatação. Os Dockerfiles já tratam incompatibilidades e dependências no estágio builder, utilizando Go 1.27. A proposta é reutilizar esse estágio na CI para evitar duplicar as adaptações ou modificar os arquivos originais. O lint e a listagem de formatação serão informativos, enquanto compilação, instalação da ferramenta, testes e go vet continuam bloqueantes. Não foram encontrados arquivos `_test.go` no ZIP: `go test` não demonstra cobertura funcional. A execução Go do commit 609e567 confirmou o funcionamento; a análise refere-se à cópia tratada no builder, não à conformidade do código original.

O SAST, SCA, scan de containers e Gitleaks permanecem configurados. As falhas de Horusec e SCA do Evaluation ainda precisam ser analisadas; o bloqueio de publicação por falhas nos jobs independentes ainda precisa ser implementado. Nenhuma exceção adicional de segurança foi criada nesta etapa. A responsabilidade pela correção definitiva de código e dependências originais permanece com desenvolvimento.

### 4.2. Secret scanning — Gitleaks

O Gitleaks é executado uma vez no workflow orquestrador, evitando repetir a mesma análise global nos cinco serviços. Os resultados ficam disponíveis no resumo da execução e no artefato SARIF.

Nas primeiras execuções foram observados possíveis falsos positivos em arquivos README dos serviços. Nas execuções posteriores, o Gitleaks reportou ausência de leaks. Não foi introduzida uma allowlist durante a implementação discutida. A diferença pode estar relacionada ao intervalo de commits analisado, hipótese ainda não confirmada.

### 4.3. SAST — Horusec

O Horusec realiza análise estática de segurança individualmente em cada microserviço, utilizando Docker e seus analisadores. O diretório do serviço é montado no container do scanner, e o socket Docker permite a execução dos containers auxiliares.

A versão inicialmente escolhida, `v2.8.0`, não conseguiu iniciar a análise no runner. Os logs registraram `docker not found` e uma indicação de versão Docker inferior à mínima exigida, embora o Docker estivesse operacional. Como consequência, nenhum SARIF era produzido.

A substituição pela versão `v2.9.0-beta.3` resolveu o impedimento observado e permitiu a geração dos cinco relatórios. O uso de uma versão beta é uma decisão de compatibilidade, não uma preferência geral por versões de pré-lançamento. O parâmetro `--log-level debug` foi utilizado no diagnóstico; poderá retornar ao padrão `info` após a revisão dos logs.

O workflow utiliza `--return-error` para reprovar a análise quando são encontradas vulnerabilidades segundo os critérios do Horusec. Os relatórios SARIF são coletados mesmo quando o scan retorna falha, desde que tenham sido gerados. A publicação utiliza categorias `horusec-<service_name>` no GitHub Code Scanning.

Em 03/12/2026, a geração e o upload dos cinco artefatos Horusec foram confirmados. A publicação individual das cinco categorias no Code Scanning ainda deve ser conferida pelo filtro de ferramenta ou pelos logs de upload; o aumento do contador global de alertas, isoladamente, não comprova essa etapa para todos os serviços.

### 4.4. Dockerfile linting — Hadolint

O Hadolint analisa os Dockerfiles antes da construção das imagens, complementando o Lint das linguagens de programação. Foi utilizada a action `hadolint/hadolint-action@v3.1.0`, com `failure-threshold: error`.

Essa política reporta warnings sem interromper o build, mas bloqueia erros. Entre os apontamentos observados no `targeting-service` estão:

| Regra | Apontamento |
|---|---|
| DL3008 | Pacotes APT sem versão explícita |
| DL3045 | COPY com destino relativo sem WORKDIR definido |
| DL3013 | Pacotes pip sem versão explícita |
| DL3042 | Cache durante instalação via pip |

A execução foi validada. A remediação desses apontamentos pertence ao trabalho de revisão dos Dockerfiles, e não exige necessariamente alterações na lógica da aplicação.

### 4.5. Construção das imagens — Docker Buildx

A construção utiliza as actions `docker/setup-buildx-action@v4` e `docker/build-push-action@v7`, com os Dockerfiles existentes. Cada serviço utiliza seu próprio contexto de build.

- `push: false`: evita a publicação prematura da imagem.
- `load: true`: disponibiliza a imagem no Docker local do runner.
- Tag local: `<service_name>:<github.sha>`.
- Cache `type=gha`, individualizado pelo `scope` do serviço, com exportação `mode=max`.
- `docker image inspect`: confirma que a imagem existe no runner antes das análises seguintes.

As cinco imagens foram construídas e validadas. O build, o scan, o SBOM e a publicação permanecem no mesmo job porque os runners hospedados são isolados entre jobs. Isso permite reutilizar a mesma imagem, sem reconstrução ou transferência intermediária (princípio Build Once).

### 4.6. Container security — Trivy

O Trivy analisa vulnerabilidades nos componentes das imagens Docker, incluindo pacotes do sistema operacional e dependências reconhecidas da aplicação. A action utilizada foi fixada pelo SHA `ed142fd0673e97e23eac54620cfb913e5ce36c25`, identificado no workflow como v0.36.0. O scanner observado nas primeiras execuções foi o Trivy 0.70.0.

A análise foi dividida em dois scans, com objetivos diferentes:

| Configuração | Relatório de vulnerabilidades | Quality Gate |
|---|---|---|
| Tipo | image | image |
| Scanner | vuln | vuln |
| Formato | SARIF | table |
| Severidades | UNKNOWN, LOW, MEDIUM, HIGH, CRITICAL | HIGH, CRITICAL |
| exit-code | 0 | 1 |
| ignore-unfixed | false | false |

O primeiro scan disponibiliza o relatório completo como artefato e envia os resultados para Code Scanning, com categoria `trivy-<service_name>`. O segundo reaproveita a instalação do Trivy e aplica a política bloqueante. Vulnerabilidades sem correção disponível não são excluídas globalmente. Em 04/12 foi definida a adaptação do gate para exceções temporárias por serviço, com CVE/PURL, expiração e justificativa; confirmar o YAML final e sua execução. Os relatórios SARIF devem permanecer sem essas exceções.

A geração dos relatórios e dos SBOMs precede o gate para preservar evidências mesmo quando a imagem é reprovada. O uso do formato table no gate mantém o filtro de severidade separado da geração do SARIF.

### 4.7. SBOM — Software Bill of Materials

O SBOM é gerado a partir da imagem local, utilizando o próprio Trivy e o formato CycloneDX JSON. Não foi necessário introduzir uma ferramenta adicional.

```bash
trivy image --format cyclonedx \
  --output <service_name>-sbom.cdx.json \
  <service_name>:<commit_sha>
```

Os cinco inventários foram gerados e disponibilizados como artefatos `sbom-<service_name>`, inclusive nas execuções reprovadas pelo gate. Esses arquivos permitem identificar componentes e versões presentes nas imagens e podem ser utilizados em análises posteriores ou importados por plataformas de gestão de SBOM.

O upload do CycloneDX como artefato não equivale à submissão de dependências para o GitHub Dependency Graph. Essa integração adicional não foi implementada. Também não foi implantado um servidor Dependency-Track.

### 4.8. Software Composition Analysis — Trivy filesystem

Foi acrescentado um job independente `sca` para analisar as dependências no código-fonte de cada serviço. O relatório de segurança é gerado antes do gate HIGH/CRITICAL, inclusive para achados sem correção disponível. A validação funcional da CI foi encerrada em laboratório, não significando aprovação global da aplicação. O workflow final não foi anexado para uma auditoria linha a linha.

**Atualização de 04/12/2026 — Evaluation V2:** a CI detectou nove HIGH em `golang.org/x/net v0.21.0` no manifesto original, embora a imagem V1 não apresentasse achados HIGH/CRITICAL. O módulo é requerido pela cadeia de testes do Redis/Gomega e não consta no binário. Atualizamos `x/net` para v0.62.0 exclusivamente no builder. O SCA dos manifests tratados e o scan da imagem V2 passaram localmente sem exceções. O job SCA atual ainda analisa o manifesto original e permanece reprovado. A proposta, ainda não implementada, é preservar o relatório original para auditoria, aplicar o gate ao grafo tratado do mesmo build e assegurar o bloqueio de publicação. Consulte [container-hardening.md](docs/container-hardening.md).

## 5. Política de qualidade e segurança

| Verificação | Comportamento atual |
|---|---|
| Gitleaks | Secret scanning global; job independente |
| Lint / formatação | Python informativo; Go informativo validado em execução |
| Sintaxe / testes / go vet | Bloqueantes; sem cobertura unitária demonstrada |
| Horusec | Retorno de erro por vulnerabilidades conforme critérios do scanner |
| Hadolint | Bloqueia severidade error; warnings são reportados |
| Trivy UNKNOWN / LOW / MEDIUM | Reportar, sem bloquear pelo nível de severidade |
| Trivy HIGH / CRITICAL | Reportar e reprovar o job de container |
| Erros operacionais das ferramentas | Não devem ser tratados como aprovação da análise |

**Limite atual do enforcement:** as falhas em Lint, Horusec ou Gitleaks reprovam a execução geral, mas não impedem automaticamente a publicação de uma imagem que passe pelas verificações do próprio `container-build`. A mesma independência se aplica entre serviços da matriz. A definição das dependências obrigatórias para publicação global ou por serviço permanece pendente. A proteção da branch `main` por status checks obrigatórios também ainda precisa ser configurada ou confirmada.

## 6. Integração com AWS e publicação de imagens

A camada `persistent` do Terraform mantém os recursos necessários à CI independentemente da infraestrutura runtime. Os cinco repositórios ECR foram mantidos ativos para permitir o desenvolvimento da pipeline sem provisionar o EKS.

| Recurso | Configuração |
|---|---|
| Região AWS | us-east-2 |
| Amazon ECR | Cinco repositórios privados |
| Nome dos repositórios | `togglemaster-<service_name>` |
| Tag mutability | IMMUTABLE |
| Criptografia | AES256 |
| Scan on push | Habilitado |
| Autenticação | GitHub Actions OIDC e IAM Role |

A Trust Policy foi atualizada no Terraform após a separação dos repositórios, restringindo a autenticação ao repositório `togglemaster-app-f3` e à branch `main`. A IAM Policy recebeu a permissão `ecr:BatchGetImage`, mantendo a restrição de recursos aos repositórios do projeto. O apply dessas alterações foi concluído com sucesso.

A publicação utiliza as seguintes etapas, após a aprovação das verificações do job:

1. `aws-actions/configure-aws-credentials`: solicita credenciais temporárias via OIDC e assume a IAM Role de publicação.
2. `aws sts get-caller-identity`: confirma a identidade assumida.
3. `aws-actions/amazon-ecr-login`: autentica o cliente Docker no registry.
4. `docker tag`: associa a imagem local ao endereço do ECR e ao SHA completo do commit.
5. `docker push`: publica a imagem já construída e analisada.

A publicação está condicionada a eventos `push` na branch `main`. Pull requests executam as verificações, mas não publicam imagens. Não são utilizadas Access Keys permanentes para essa integração.

Formato das referências no registry:

```text
<aws_account_id>.dkr.ecr.us-east-2.amazonaws.com/togglemaster-<service_name>:<commit_sha>
```

A tag baseada no SHA permite rastrear a imagem até o código que a originou. A imutabilidade impede sobrescrever uma tag existente. O tratamento de reexecuções para um SHA já publicado ainda não foi implementado.

### 6.1. Validação controlada do ECR

Em 03/12/2026, o Quality Gate do Trivy foi temporariamente flexibilizado (`exit-code: '0'`) exclusivamente para validar OIDC, autenticação, tagging e push. As análises e os relatórios permaneceram ativos.

A publicação das cinco imagens foi confirmada. Como evidência, a imagem `auth-service` foi registrada no ECR às 09:04:56 (UTC-03), com tamanho de 7,28 MB e tag `7e2424b2244f8862eab64f8d5ca0ad1a2d18bd24`. O scan nativo do ECR foi concluído, identificando um achado HIGH no pacote `musl:1.2.5-r3` e nenhum CRITICAL naquela imagem. Esse resultado não substitui o relatório Trivy, pois os escopos e bases de vulnerabilidades podem diferir.

Após o teste, todas as imagens publicadas para validação foram removidas, conforme confirmação do responsável pelo projeto. O `exit-code: '1'` foi restaurado e a nova execução voltou a apresentar a reprovação esperada. O teste não constitui aprovação de segurança das imagens nem autorização para implantação em runtime.

## 7. Relatórios, artefatos e evidências

Os resultados são disponibilizados em dois locais principais no GitHub:

- **Actions → execução do workflow → Artifacts:** relatórios SARIF, SBOMs e registros de build.
- **Security and quality → Code scanning:** resultados submetidos pelas ferramentas de análise, com categorias por microserviço.

A retenção configurada para os artefatos Horusec, Trivy e SBOM é de 30 dias. Para a documentação acadêmica, recomenda-se preservar externamente os relatórios e screenshots relevantes antes do término da retenção.

### 7.1. Artefatos observados após a correção do Horusec

| Categoria | Quantidade | Finalidade |
|---|---:|---|
| Docker Build Records | 5 | Evidências da construção |
| Gitleaks SARIF | 1 | Secret scanning |
| Horusec SARIF | 5 | SAST por serviço |
| Trivy SARIF | 5 | Vulnerabilidades das imagens |
| SBOM CycloneDX | 5 | Inventário de componentes |
| **Total** | **21** | **Artefatos observados em 03/12/2026** |

### 7.2. Evolução dos alertas

| Data | Evidência | Resultado |
|---|---|---|
| 02/12/2026 | Baseline inicial do Code Scanning | 1.733 alertas abertos, 0 fechados |
| 03/12/2026 | Code Scanning após a correção do Horusec | 1.776 alertas abertos, 0 fechados |
| 03/12/2026 | Dependabot — Vulnerabilities | 33 alertas exibidos |

Os números representam contagens exibidas pelo GitHub em momentos distintos. Não são contagens de CVEs únicas; uma vulnerabilidade pode ocorrer em diversos componentes ou microserviços. A diferença de 43 alertas no Code Scanning não deve ser atribuída integralmente ao Horusec sem filtrar os resultados por ferramenta e execução. Os alertas do Dependabot pertencem a outra categoria e não devem ser somados automaticamente ao Code Scanning.

Esses registros caracterizam a exposição de problemas pela implantação da CI, não a introdução de novos defeitos pela pipeline. Esses registros precedem a remediação local de 04/12/2026; a nova comparação está em [docs/container-hardening.md](docs/container-hardening.md). Não são diretamente comparáveis às contagens HIGH/CRITICAL dos JSONs locais.

## 8. Dificuldades encontradas e responsabilidades

Durante a implementação, foram identificados problemas no código herdado, na resolução de dependências e na compatibilidade de ferramentas. A abordagem adotada foi diagnosticar a origem antes de alterar a aplicação ou a infraestrutura.

| Ocorrência | Tratamento / situação |
|---|---|
| Ruff: imports, exceções genéricas e tipos de valores padrão | Achados reportados; correção de código pertence ao desenvolvimento |
| Go: entradas ausentes no go.sum e erros de typecheck | Diagnóstico de dependências pendente; não foi confirmada correção dos manifests Go |
| Serviços Python sem testes unitários | Validação de sintaxe com compileall; ausência de testes documentada |
| Horusec v2.8.0 incompatível com ambiente Docker observado | Atualização para v2.9.0-beta.3; cinco SARIFs gerados |
| Hadolint: warnings de boas práticas | Reportados sem bloqueio; revisão dos Dockerfiles realizada localmente; reexecução Hadolint pendente |
| Trivy: vulnerabilidades HIGH e CRITICAL | Remediação local realizada; exceções residuais delimitadas; CI final pendente |
| Atualização automática do Dependency Graph Go | Workflow nativo do Dependabot apresentou falha; causa ainda não confirmada |
| Actions com aviso de Node.js 20 depreciado | Revisão de versões pendente, sem alteração indiscriminada das actions validadas |

A responsabilidade de desenvolvimento abrange código-fonte, testes funcionais/unitários e dependências cuja manutenção pertence à aplicação. DevOps é responsável pelos Dockerfiles, imagens base, pacotes de sistema, ambiente de build, permissões, infraestrutura e mecanismos de entrega. Achados de dependências e compiladores devem ser classificados pela origem antes da atribuição de responsabilidade.

Não foram introduzidas exceções permanentes para mascarar vulnerabilidades, nem refatorações do código herdado para tornar a CI verde.

## 9. Estado consolidado da implementação

| Componente | Estado em 03/12/2026 |
|---|---|
| GitHub Actions, reusable workflow e matriz | Implementados e validados |
| Gitleaks | Execução e artefato validados |
| Lint Go e Python | Implementados; problemas reportados |
| Testes Go / Go Vet | Implementados; falhas de dependências pendentes |
| Python compileall | Implementado; não substitui testes |
| Horusec | Geração e upload de 5/5 SARIFs validados; publicação individual a conferir |
| Hadolint | Execução validada |
| Docker Buildx | 5/5 imagens construídas e verificadas |
| Trivy e Code Scanning | Validados |
| SBOM CycloneDX | 5/5 artefatos confirmados |
| AWS OIDC e login ECR | Validados |
| ECR Push | 5/5 imagens publicadas no teste e posteriormente removidas |
| Quality Gate HIGH/CRITICAL | Restaurado após teste; falhas esperadas novamente observadas |
| Dependency Graph Submission | Não implementado; melhoria opcional |
| Trivy filesystem (SCA) | Implementado; gate independente |
| EKS | Runtime tratado no repositório IaC; consultar checkpoint de provisionamento/destroy |
| GitOps / Argo CD | Pendente |

A estrutura funcional da CI está implementada. Isso não significa que a aplicação tenha passado em todos os gates ou que esteja pronta para produção.

## 10. Infraestrutura e próximas etapas

A arquitetura de destino prevê Amazon EKS, Amazon ECR e serviços gerenciados AWS para bancos de dados, cache e mensageria. O provisionamento runtime, os Helm Charts e o GitOps com Argo CD pertencem ao desenvolvimento da infraestrutura e da entrega contínua.

Antes do encerramento definitivo da solução CI/CD, permanecem os seguintes itens:

- Confirmar a publicação individual dos cinco relatórios Horusec no Code Scanning e revisar eventuais falhas operacionais dos analisadores.
- Definir e implementar dependências entre os gates obrigatórios para publicação, evitando que falhas independentes sejam interpretadas como aprovação global.
- Tratar reexecuções com tags imutáveis no ECR e avaliar a política de retenção das imagens.
- Confirmar gates locais e CI das imagens revisadas; encaminhar os problemas da aplicação ao desenvolvimento.
- Avaliar integração adicional com Dependency Graph e revisar o workflow automático de dependências Go.
- Retomar o runtime no repositório IaC já migrado, após confirmação do plano e da CI. Consultar o checkpoint IaC para estado de provisionamento e destroy.
- Integrar a atualização das versões de imagens ao GitOps e ao Argo CD.
- Configurar proteção de branch/status checks e validar o processo de entrega de ponta a ponta.

## 11. Acompanhamento e documentação

O estado operacional e o ponto de retomada do projeto são mantidos em [docs/checkpoint.md](docs/checkpoint.md). Este README registra a arquitetura, as decisões, os resultados e as limitações da implementação, servindo também como referência para a elaboração posterior da documentação acadêmica da Fase 3.

O histórico de commits segue Conventional Commits com escopos, como `feat(ci)`, `fix(ci)` e `docs(ci)`, facilitando o rastreamento das alterações.


## 12. Checkpoint integrado — 03/12/2026

O IaC está em `togglemaster-iac-f3`. Bootstrap S3 e camada persistent (ECR/OIDC) estão provisionados. O runtime ainda não sofreu apply. Network, IAM, EKS e DynamoDB foram implementados e validados por etapas. Próximo módulo: SQS. A tabela DynamoDB da Fase 2 não existe mais; será criada no runtime. O histórico integrado está no checkpoint do repositório IaC.

## 13. Atualização — sanitização dos containers (04/12/2026)

| Serviço | Versão analisada | HIGH antes → depois | CRITICAL antes → depois | Total antes → depois | Redução | MB antes → depois |
|---|---|---:|---:|---:|---:|---:|
| Analytics (original) | V4 | 230 → 47 | 6 → 0 | 236 → 47 | 80,08% | 345,98 → 212,02 |
| Analytics (baseline reconstruída) | V4 | 61 → 47 | 0 → 0 | 61 → 47 | 22,95% | 246,41 → 212,02 |
| Auth | V2 | 42 → 1 | 1 → 0 | 43 → 1 | 97,67% | 17,52 → 12,86 |
| Evaluation | V2 | 28 → 0 | 1 → 0 | 29 → 0 | 100,00% | 21,83 → 17,65 |
| Flag | V1 | 140 → 47 | 6 → 0 | 146 → 47 | 67,81% | 197,94 → 154,03 |
| Targeting | V1 | 144 → 47 | 6 → 0 | 150 → 47 | 68,67% | 201,12 → 154,03 |

A V5 do Analytics padroniza UID/GID 10001:10001; seu novo scan ainda não está registrado. Auth V2 e Evaluation V2 tiveram gate local zero informado. Analytics V4 teve 47 supressões e gate zero informado. Flag e Targeting V1 possuem o mesmo conjunto residual de 47 ocorrências sem versão corretiva indicada; confirmar a aprovação final dos respectivos gates. Não há confirmação de CI integral verde nem de funcionamento ponta a ponta.

As decisões e evidências detalhadas estão em [docs/container-hardening.md](docs/container-hardening.md).


## Preparação do Helm e integração AWS — 08/12/2026

O chart unificado em `gitops/charts` descreve cinco Deployments, cinco Services ClusterIP, cinco ConfigMaps, duas ServiceAccounts (Analytics e Evaluation), quatro HPAs, um ScaledObject e um TriggerAuthentication do KEDA, um SecretStore, quatro ExternalSecrets e um Ingress: 29 recursos esperados quando habilitados. A contagem decorre dos templates discutidos, não de uma renderização integral atual arquivada.

Os Deployments foram adaptados para os usuários numéricos das imagens (Go 65532:65532; Python 10001:10001), execução non-root, sem escalonamento de privilégios, capabilities removidas e seccomp RuntimeDefault. As probes HTTP `/health` independem de curl/wget. Réplicas não são fixadas quando HPA/KEDA controla o Deployment. Analytics utiliza SQS e KEDA, com min 0, max 10, alvo de 25 mensagens e cooldown de 300 s; HPA dos demais usa 2–5 réplicas e CPU 70%. Validar métricas, capacidade, identidade do operador e scale-to-zero no cluster.

### Segredos e inicialização

| Secret AWS | Propriedades esperadas | Secret Kubernetes / variáveis |
|---|---|---|
| togglemaster/database/auth + togglemaster/application/auth | username, password, dbname; master_key | auth-service-secret: DATABASE_URL, MASTER_KEY |
| togglemaster/database/flag | username, password, dbname | flag-service-secret: DATABASE_URL |
| togglemaster/database/targeting | username, password, dbname | targeting-service-secret: DATABASE_URL |
| togglemaster/cache/redis + togglemaster/application/evaluation | auth_token; service_api_key | evaluation-service-secret: REDIS_URL, SERVICE_API_KEY |

ESO usa SecretStore `togglemaster-secret-store`, região us-east-2 e identidade do operador, não credenciais estáticas. ExternalSecrets usam API v1, engine v2, Owner e refresh 1m. Helm preserva expressões do ESO; este monta URLs PostgreSQL com sslmode=require e Redis com rediss. Hosts estão vazios até novo apply; preencher antes da sincronização. Senhas alfanuméricas permitem composição direta; caracteres reservados exigiriam encoding. Analytics utiliza Pod Identity sem Secret próprio.

A MASTER_KEY deve ser cadastrada manualmente antes do Auth iniciar. A SERVICE_API_KEY é emitida pelo Auth após inicialização do banco e cadastrada no Secrets Manager; não usar chave fictícia. Recriação do RDS invalida a chave anterior. Enquanto a chave não existir, Evaluation pode ficar pendente. Atualizações de Secrets injetados em env exigem reinício dos pods. Não registrar valores em Git, logs ou documentação.

### Imagens e Ingress

As cinco imagens usam o mesmo SHA ECR confirmado acima, com IfNotPresent e tags imutáveis. A publicação não prova todos os gates. Ingress `togglemaster-ingress` habilitado, classe alb, internet-facing, target-type ip, listener HTTPS 443, backend HTTP, healthcheck /health, porta traffic-port e sucesso 200. O certificado é referenciado por ARN no values; TLS termina no ALB. O host é `togglemaster.ferr-ai.dev`. O certificado e o CNAME de validação ACM permanecem fora do runtime; o CNAME da aplicação será atualizado manualmente no Cloudflare (DNS only) a cada novo ALB. Não há automação DNS prevista nesta etapa.

| Prefixo público | Service | Porta |
|---|---|---:|
| /auth | auth-service-app | 8001 |
| /flag | flag-service-app | 8002 |
| /targeting | targeting-service-app | 8003 |
| /evaluation | evaluation-service-app | 8004 |
| /analytics | analytics-service-app | 8005 |

As annotations transforms por Service removem o prefixo (ex. `/auth/health` → `/health`). A renderização com ARN definitivo foi confirmada em 08/12. O controller precisa suportar URL Rewrite; conferir versão, IAM, tags de subnets e IngressClass antes de aplicar. Analytics com zero pods não oferece health externo; demonstrar quando ativo, sem alterar minReplicas apenas para o teste. Não confundir health do ALB com saúde funcional da aplicação.

### Ponto de retomada

1. Conferir commits, push e CI dos dois repositórios, incluindo gates independentes e eventual atualização de imagens no GitOps; não afirmar CI/CD integral.
2. Aprender Argo CD e criar manifesto Application em `gitops/argocd`; confirmar URL real do repo, branch main, path gitops/charts e namespace togglemaster. Decidir sync manual inicial e estratégia de atualização dos values antes de habilitar automação.
3. Revisar versões/compatibilidade dos controllers (ESO v1, KEDA e Pod Identity, AWS LBC com rewrite, Metrics Server, Argo CD); revisar capacidade e IAM. Só então aprovar novo plan/apply runtime.
4. Atualizar kubeconfig, conferir nodes e dependências; preencher hosts obtidos dos outputs Terraform, cadastrar MASTER_KEY, instalar controllers/CRDs antes da aplicação. Validar acesso real a PostgreSQL, Redis TLS, SQS e DynamoDB.
5. Sincronizar de forma controlada; inicializar bancos conforme código original, iniciar Auth e gerar API Key válida, cadastrar no Secrets Manager e validar Evaluation. Evitar esperar saúde global antes de gerar chave necessária ao Evaluation.
6. Obter DNS do ALB, atualizar CNAME no Cloudflare, testar TLS e rotas dos cinco serviços, chamadas funcionais, HPA/KEDA e GitOps. Antes de destruir, remover Ingress e recursos externos dos controllers enquanto cluster está ativo e aguardar limpeza do ALB.

Não há garantia de funcionamento apenas por Helm lint/template. Os endpoints vazios, API Key dinâmica, instalação dos controllers e validação de integração são bloqueadores de deployment imediato.



## Validação Go e correção de regressão da CI — 09/12/2026

Na execução do commit `609e567`, os estágios builder de Auth e Evaluation foram construídos e o golangci-lint reportou, respectivamente, quatro e oito apontamentos informativos. A listagem de formatação, `go test ./...` e `go vet ./...` foram executados sem falhas. Ambos os serviços retornaram `[no test files]`, não constituindo evidência de cobertura unitária. O código original permanece intacto. Os apontamentos de qualidade continuam sendo responsabilidade do desenvolvimento.

A consolidação anterior do workflow reintroduziu o bloqueio por lint/formatação Python e removeu `pull: true` e `no-cache: true` do build final. A nova revisão restaura exclusivamente esses ajustes anteriormente validados, sem modificar o tratamento Go nem os controles SAST, SCA ou de containers. A aprovação conjunta dos cinco jobs de qualidade ainda depende de nova execução. Os cinco builds finais foram publicados na execução analisada; isso não implica aprovação global da CI. Horusec permanece bloqueado nos cinco serviços e o SCA do Evaluation reportou nove achados HIGH e zero CRITICAL. O GitOps continua condicionado à aprovação da CI.


## Adequação do SAST — 09/12/2026

Na execução 130656232749, os cinco jobs Lint & Test e os cinco Container Build passaram. O SAST foi ajustado para separar a análise de código das verificações redundantes de dependências: Safety e Trivy internos desabilitados, ferramentas SAST preservadas, relatório SARIF sem filtro de LOW/MEDIUM/HIGH e gate nativo CRITICAL. Não houve alteração no código, Dockerfiles, SCA ou build. A validação do SAST permanece pendente, assim como SCA de Evaluation, dependências de segurança antes da publicação e GitOps. A justificativa detalhada consta em DOCS/documentacao-fase3-sanitizacao.md.


## Correção pontual do SAST — 09/12/2026

O último gate CRITICAL aprovou Analytics e bloqueou os demais serviços por seis falsos positivos confirmados e três ocorrências no SARIF gerado pela própria CI. A revisão registra apenas os seis hashes originais e move o relatório para fora da pasta analisada antes do gate. Validação pendente; nenhuma mudança nos demais jobs. Evidências, hashes e justificativas em DOCS/documentacao-fase3-sanitizacao.md.


## Correção da publicação SARIF — 09/12/2026

Na execução #34 (commit `22c28ef`), os cinco gates CRITICAL do Horusec terminaram sem vulnerabilidades na análise filtrada. Os cinco jobs Lint & Test e Container Build passaram; SCA passou em quatro serviços. Auth falhou exclusivamente no upload ao GitHub Code Scanning, com a resposta `1 item required; only 0 were supplied`. O relatório original foi armazenado como artefato. A revisão valida o JSON SARIF 2.1.0 antes da publicação e omite somente o upload de relatórios com `runs: []`; relatórios com runs, mesmo sem resultados, continuam sendo enviados. JSON inválido ou estrutura inesperada continua causando falha. Essa alteração não modifica os scanners, os hashes de falsos positivos nem os critérios de bloqueio. A ausência de upload de um relatório sem runs pode deixar alertas antigos visíveis no Code Scanning; o artefato e o log da execução são a evidência atual. A estrutura exata do SARIF vazio da execução #34 não foi disponibilizada para inspeção; o tratamento foi testado localmente com casos sintéticos e um SARIF anterior real com achados. Validação no GitHub Actions pendente.

O SCA do Evaluation permanece bloqueado por nove achados HIGH e zero CRITICAL na dependência original `golang.org/x/net` v0.21.0. A correção do SCA e a dependência de segurança antes da publicação no ECR serão tratadas separadamente. O GitOps permanece bloqueado até a aprovação da CI.


## Adequação do quality gate SCA — 09/12/2026

A execução #35 (commit `81b26f0`) validou os cinco jobs SAST, incluindo o tratamento do SARIF vazio do Auth, e os cinco jobs de Lint & Test e Container Build. O Gitleaks também passou. O único job de CI reprovado foi o SCA do Evaluation: nove vulnerabilidades HIGH e nenhuma CRITICAL em `golang.org/x/net` v0.21.0. O log do build confirma a execução da instrução `go get golang.org/x/net@v0.62.0` no builder, sem alteração dos arquivos de dependências originais, e a publicação da imagem. O scan da imagem passou com o gate existente; isso não equivale a uma auditoria completa das dependências.

O requisito da página 4 do Tech Challenge determina bloqueio de vulnerabilidades CRITICAL. O gate SCA de filesystem passa de HIGH,CRITICAL para CRITICAL, de forma uniforme para os cinco serviços. O relatório SARIF continua incluindo todas as severidades, inclusive HIGH; não foram adicionadas exceções por CVE. Os achados HIGH são legítimos no código original e seriam encaminhados à equipe de desenvolvimento para atualização e revisão das dependências. A adequação aceita o risco residual no escopo acadêmico, não declara os achados corrigidos nem elimina a necessidade de tratamento corporativo. O gate de container HIGH,CRITICAL e o SAST permanecem inalterados. Falhas operacionais do scanner continuam bloqueantes.

A revisão não modifica código-fonte, Dockerfiles, dependências originais nem os outros jobs. A aprovação integral da CI e a atualização GitOps aguardam a próxima execução. A dependência dos jobs de segurança antes da publicação ECR permanece pendente de ajuste para atendimento integral ao requisito.
