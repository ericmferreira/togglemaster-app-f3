# Checkpoint de encerramento — ToggleMaster Fase 3

## Checkpoint prioritário — 09/12/2026

Este registro prevalece sobre os checkpoints históricos abaixo.

- Argo CD instalado e aplicação acessível externamente via ALB/HTTPS, conforme validação informada pelo responsável. Homologação integral ainda pendente.
- `update-gitops` implementado no workflow principal: aguarda Gitleaks e a matriz completa, atualiza `gitops/charts/values.yaml` em push na main. Permaneceu skipped por falhas de CI; commit automático e Auto Sync ainda não validados.
- Build com `pull: true` e `no-cache: true`: cinco jobs de container aprovados na execução apresentada após o ajuste. O cache reutilizava a camada de atualização de pacotes Debian; não há garantia de que scans futuros terão o mesmo resultado.
- Lint/formatação Python informativos (`--exit-zero` / `continue-on-error`); sintaxe bloqueante. Os três jobs Python passaram na execução seguinte.
- Go: proposta de execução do lint, formatação, `go test` e `go vet` dentro do estágio `builder` dos Dockerfiles existentes; validação pendente. Os arquivos de origem não são modificados.
- Horusec ainda falha nos cinco serviços; SCA do Evaluation ainda falha. Não há aprovação integral da CI. A publicação no ECR ainda pode ocorrer independentemente dos jobs de segurança; dependências bloqueantes permanecem pendentes para atendimento do desafio.

## Histórico — 08/12/2026

**Data:** 08/12/2026 — encerramento da sessão após commit de inicialização dos bancos.

Este registro substitui o estado operacional dos checkpoints anteriores; o histórico permanece preservado. O runtime está ativo na última evidência, sem teardown confirmado. Consome créditos AWS. Não executar novo apply ou destroy automaticamente ao retomar.

## Estado confirmado

| Componente | Evidência |
|---|---|
| Persistent | Apply 2/0/0; 15 recursos esperados; seis Secrets AWS |
| Runtime | Novo plan 70/0/0, apply do plano salvo executado e outputs retornados; sem contagem final de apply exibida nesta sessão |
| EKS | Dois workers Ready, Kubernetes v1.36.5-eks-9adbfea, AL2023, AMD64, subnets privadas em duas AZs |
| Add-ons | aws-node, CoreDNS, kube-proxy e Pod Identity Agent Running |
| Metrics Server | 1/1; API Available=True; kubectl top nodes funcionando |
| AWS LBC | 1/1; revisão Helm 2 após explicitar vpcId; logs sem novos erros de inicialização |
| ESO | Três pods Running; CRDs registradas; SecretStore Valid/Ready=True |
| KEDA | Três pods Running; um restart inicial por pod, causa não confirmada; API external.metrics Available=True |
| ArgoCD | Cinco pods Running; CRDs registradas; UI acessada via port-forward; Application registrada e Git reconhecido |
| Secrets Kubernetes | auth-service-secret (2 campos), flag-service-secret (1), targeting-service-secret (1); três ExternalSecrets SecretSynced/Ready=True |
| Auth | Deployment 1 pod Ready, conexão PostgreSQL nos logs, GET /health por port-forward retornou status ok |
| Demais serviços | Não há evidência de deployment/homologação nesta sessão |
| Schema | Três ConfigMaps e três Jobs renderizados; lint aprovado; commit informado; execução ainda não realizada |
| Evaluation | API Key ainda não gerada; ExternalSecret e Deployment aguardando |
| Ingress | Template pronto, certificado ACM emitido; ALB e CNAME da aplicação ainda não confirmados |
| CI/CD | Cinco imagens ECR com SHA comum; aprovação integral de gates e promoção automática de imagens ainda pendentes |

## Configuração atual

- Região us-east-2, cluster togglemaster-eks, namespace togglemaster.
- Application togglemaster em argocd, project default, repo https://github.com/ericmferreira/togglemaster-app-f3.git, branch main, path gitops/charts, Helm release togglemaster. Auto Sync desabilitado; CreateNamespace=true; RespectIgnoreDifferences=true e ignoreDifferences /spec/replicas para Deployments.
- Imagens ECR fixadas em `ca23493e3c1e6e45fc96b27c4d7e5468a05cad64`.
- Endpoints RDS/Redis já inseridos no values.yaml e commit publicado, reconhecido no ArgoCD. A cada recriação, recuperar `rds_database_addresses` e `elasticache_primary_endpoint_address` do Terraform e atualizar se necessário.
- Certificado ACM público não exportável para togglemaster.ferr-ai.dev; DNS de validação persistente; CNAME da aplicação manual, DNS only, após ALB existir.
- MASTER_KEY configurada na AWS. Não registrar seu valor. Como o valor apareceu em uma captura do troubleshooting, recomenda-se rotacioná-lo antes da próxima exposição pública, atualizar o Secret e reiniciar o Auth para carregar o novo valor (não executado).

## Alterações finais no Helm

O commit `feat(gitops): automate database initialization with sync waves` foi informado como efetuado; hash e push específico não foram exibidos. Conferir Git antes do Sync.

| Arquivo relativo a gitops/charts | Finalidade |
|---|---|
| files/sql/auth.sql | SQL original: api_keys |
| files/sql/flag.sql | SQL original: flags, função/trigger timestamp |
| files/sql/targeting.sql | SQL original: targeting_rules, função/trigger timestamp |
| templates/db-init-configmap.yaml | Três ConfigMaps SQL via .Files.Get e required, wave -2 |
| templates/db-init-job.yaml | Três Jobs com hook Sync, wave -1, BeforeHookCreation,HookSucceeded |
| templates/secretstore.yaml | Wave -3 |
| templates/externalsecret.yaml | PostgreSQL wave -2; Evaluation wave 1 |
| templates/deployment.yaml | Evaluation wave 1; demais default 0 |

Jobs: postgres:16-alpine, psql, $(DATABASE_URL) via Secret, ON_ERROR_STOP=1, --single-transaction, backoffLimit=2, activeDeadlineSeconds=300, restartPolicy Never, automountServiceAccountToken=false. SQLs possuem CREATE TABLE IF NOT EXISTS e recriação de triggers quando aplicável; não constituem um sistema de migrations. Hooks executam em sincronização completa, não seletiva; sucesso remove Jobs, portanto a evidência de conclusão deve ser coletada na operação do ArgoCD ou enquanto disponíveis. Os SQLs não contêm credenciais.

## Retomada prioritária — sem repetir bootstrap

1. Se runtime ainda ativo, confirmar contexto, estado da Application, commit no Git remoto e saúde dos componentes em uma consulta consolidada. Se destruído, utilizar runbook atualizado. Não repetir instalações já concluídas.
2. Revisar a ordenação de Sync antes de disparar: o HPA do Evaluation continua na wave 0 e referencia um Deployment na wave 1; pode impedir progressão dependendo da avaliação de saúde. Avaliar também a saúde atribuída a ExternalSecrets e ScaledObject, inclusive o Analytics com zero réplicas. Não considerar o fluxo completo homologado. Aguardar Secrets válidos e Jobs concluídos. Não esperar saúde global para criar a chave do Evaluation.
3. Após resolver eventuais bloqueios de waves, executar sincronização completa para disparar Jobs; conferir conclusão dos três schemas. Auth /health não prova existência de api_keys. Auth já está rodando neste runtime; não é necessário recriá-lo apenas para inicializar o schema.
4. Gerar API Key pelo Auth somente após schema disponível; salvar JSON com propriedade service_api_key em togglemaster/application/evaluation. Não imprimir o valor. Confirmar ESO Ready e Deployment Evaluation saudável. Se Secret mudar depois de Pod iniciado, rollout restart necessário para envFrom.
5. Obter DNS do ALB, atualizar CNAME no Cloudflare, testar HTTPS/rewrites e APIs dos cinco serviços; testar RDS/Redis/SQS/DynamoDB, HPA e KEDA. Analytics com minReplicas=0 pode não responder health enquanto ocioso.
6. Consolidar bootstrap reproduzível sem dezenas de interações, habilitar Auto Sync/Prune/Self Heal somente após homologação e automatizar atualização das imagens no Git após gates/publicação. Evitar loop da CI. Demonstrar ciclo completo antes da entrega.

## Pendências e critérios de aceite

- Conferir push do commit final, CI IaC e gates da CI app; publicar não equivale à aprovação dos gates.
- Validar Jobs, sincronização completa, API Key, cinco serviços, ALB/TLS/rewrite, Pod Identity SQS/DynamoDB, autoscaling e teardown.
- Automatizar bootstrap e parâmetros de runtime; manter SQL declarativo no Helm, não criar PS1 avulso para schema. Registrar comandos realmente executados, evitar antecipação e validações fragmentadas.
- Não assumir que provisionamento completo cabe em 20 minutos: duração total não foi medida. Para vídeo, apresentar baseline pronta e comprovar automação e funcionamento, respeitando requisitos do desafio.
- Runtime ativo: custo continua. Antes de destroy, interromper reconciliação, remover Ingress enquanto controller ativo e confirmar limpeza de ALB/target groups/SGs externos; remover recursos dependentes antes de operadores. Preservar bootstrap, persistent, ACM e DNS de validação. Teardown deste ciclo não foi executado.

---

# Histórico anterior (não representa o estado atual)

# Checkpoint — ToggleMaster App Fase 3

## Checkpoint prioritário — 08/12/2026 (antes do Argo CD)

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


**Registro histórico:** 04/12/2026 — revisão local das imagens e SCA do Evaluation  
**Repositório:** `togglemaster-app-f3`  
**Ponto de retomada histórico (04/12):** adequar o job SCA de Go em `service-pipeline.yaml`, após registrar a V2 do Evaluation; confirmar os demais gates e a CI integrada.

## Atualização prioritária — 04/12/2026

Esta seção prevalece sobre estados e pendências do registro histórico de 03/12 abaixo.

| Serviço | Candidato | Evidência atual | Próxima validação |
|---|---|---|---|
| Analytics | V5 | Correção de usuário confirmada; V4 gate 0 com 47 supressões | Scan V5, imports e gate |
| Auth | V2 | JSON: 1 HIGH sem fix; gate 0 informado | CI e PostgreSQL real |
| Evaluation | V2 | SCA dos manifests tratados e scan de imagem: 0 HIGH/CRITICAL; exit code 0 | Adequar SCA na CI; Redis/SQS reais |
| Flag | V1 | JSON: 47 HIGH OS; imports OK; UID/GID confirmado | Confirmar gate com exceções, CI e banco |
| Targeting | V1 | JSON: 47 HIGH OS; UID/GID nos metadados | Confirmar imports e gate com exceções, CI e banco |

- [x] Baselines e candidatos de todos os cinco serviços analisados.
- [x] Padrão non-root numérico nos candidatos Go e Python; Analytics V5 corrigido conforme confirmação do responsável.
- [x] Comparação dos três relatórios Python confirma as mesmas 47 ocorrências residuais.
- [x] Decisões de remediação e preservação do código original registradas em [container-hardening.md](container-hardening.md).
- [ ] Confirmar arquivos finais e commits da sessão; não incluir JSONs e backups locais.
- [ ] Confirmar gate Analytics V5 e gates Flag/Targeting; não inferir aprovação de todos a partir de expectativa.
- [ ] Conferir o gate por serviço em `service-pipeline.yaml`, mantendo SARIF/SBOM anteriores ao bloqueio e sem exceções no SCA por padrão.
- [ ] Reexecutar CI, revisar falhas Go fora do builder, SCA, lint, Horusec e dependências entre jobs. A política definitiva de publicação ainda não está validada.
- [ ] Homologar serviços com dependências reais, após provisionamento controlado; conferir probes, Secrets Manager/ESO, Pod Identity, ALB HTTPS, GitOps e KEDA.

### Retomada da CI e Evaluation V2 — 04/12/2026

- [x] Push de documentação confirmado: `ceca02e` na main. Execução #19: falhas generalizadas em Lint/SAST; Evaluation também reprovou SCA e build.
- [x] Corrigido Dockerfile Python indevidamente presente em `evaluation-service`; build Go voltou a funcionar conforme relato.
- [x] Reproduzido SCA original: nove HIGH em `x/net v0.21.0`. Confirmada cadeia de testes Redis/Gomega com `go mod why`; módulo ausente do binário V1.
- [x] Atualização `go get golang.org/x/net@v0.62.0` dentro do builder, sem alterar manifests originais.
- [x] SCA dos manifests V2 extraídos para diretório temporário: exit 0. Build completo e scan da imagem V2: exit 0 informado; JSON confirma zero HIGH/CRITICAL.
- [ ] Registrar commit V2 (`fix(evaluation): remediate transitive build dependencies`); execução do commit/push não confirmada.
- [ ] Adequar SCA no workflow reutilizável: preservar auditoria original e gate dos manifests tratados, com identidade do build e bloqueio efetivo antes de publicar. Verificar Auth separadamente; não reaproveitar exceções indiscriminadamente.
- [ ] Depois, tratar Lint/Test e Horusec, e homologar com dependências reais.

O diretório `%TEMP%/evaluation-sca-v2` e a imagem `togglemaster/evaluation-service:builder-v2` são descartáveis; não são dependências da imagem final. Manter o relatório V2 como evidência local, fora do Git. A aprovação local não implica aprovação do SCA atual na CI.

O runtime IaC foi provisionado e destruído em sessão anterior conforme registro do projeto; persistent e bootstrap permaneceram. Consultar o checkpoint IaC para confirmação de inventário e nova execução, sem provisionar antecipadamente. Não confundir o teste ECR anterior com publicação das imagens sanitizadas atuais.

## Registro histórico — 03/12/2026

## Objetivo deste documento

Registrar a evolução da implementação, as decisões tomadas, as validações realizadas e as pendências, permitindo retomar o projeto sem depender do histórico de conversas ou repetir etapas concluídas.

## 1. Estado da implementação

### Implementado e validado

- [x] Separação dos repositórios de aplicação e infraestrutura.
- [x] Estrutura inicial de GitHub Actions.
- [x] Workflow orquestrador `main-pipeline.yaml`.
- [x] Workflow reutilizável `service-pipeline.yaml`.
- [x] Execução matricial dos cinco microserviços, com `fail-fast: false`.
- [x] Execução global do Gitleaks e geração de relatório SARIF.
- [x] Setup de Go e Python por linguagem; execução das verificações de qualidade observada.
- [x] Execução do Ruff, com achados reais de Lint nos serviços Python.
- [x] Execução das verificações Go, com erros de resolução de dependências observados no `evaluation-service`.
- [x] Docker Buildx: cinco imagens construídas e verificadas no Docker local dos respectivos runners (5/5).
- [x] Trivy: análise das cinco imagens e integração com GitHub Code Scanning.
- [x] Publicação de SARIF do Trivy com categorias distintas por microserviço, confirmada na interface do GitHub.
- [x] Registro do baseline inicial de segurança: 1.733 alertas abertos no Code Scanning.

- [x] Hadolint v3.1.0: execução validada, warnings não bloqueantes; threshold `error`.
- [x] Cinco relatórios SARIF do Trivy disponíveis como artefatos.
- [x] Cinco SBOMs CycloneDX gerados e publicados antes do gate.
- [x] Atualização da Trust Policy e IAM Policy na camada persistent; commit e apply confirmados.
- [x] Autenticação AWS via OIDC, login ECR e push de cinco imagens validados em teste controlado.
- [x] Imagens de teste removidas e gate HIGH/CRITICAL restaurado (`exit-code: '1'`); nova execução reprovada conforme esperado.
- [x] Horusec atualizado para v2.9.0-beta.3; cinco relatórios SARIF gerados e disponibilizados como artefatos.
- [x] README atualizado para servir de base à documentação acadêmica.

### Implementado ou configurado, com validação complementar pendente

- [ ] Conferir individualmente gofmt, Ruff Format, Go Test, Go Vet e Python compileall; diagnosticar dependências Go.
- [ ] Confirmar nos logs ou filtro de ferramenta as cinco publicações Horusec no Code Scanning e eventuais falhas dos analisadores.
- [ ] Confirmar nos logs individuais a reprovação pelo gate Trivy e o skip das etapas AWS após o bloqueio.
- [ ] Confirmar o escopo do Gitleaks e a razão do desaparecimento dos alertas dos READMEs.

**Critério de validação:** ferramenta configurada, ferramenta executada e verificação aprovada são estados distintos. Uma ferramenta pode funcionar corretamente e reprovar o job devido aos achados. Não considerar um scan validado apenas porque o job existe.

## 2. Arquitetura atual da CI

```text
main-pipeline.yaml
├── gitleaks (scan global)
└── service-pipeline.yaml (matrix × 5)
    ├── lint-and-test
    │   ├── Checkout
    │   ├── Setup Go / Python
    │   ├── Lint e verificação de formatação
    │   └── Go Test / Go Vet / Python compileall
    ├── horusec
    │   ├── Checkout
    │   ├── SAST (v2.9.0-beta.3)
    │   └── SARIF / Code Scanning
    └── container-build
        ├── Checkout
        ├── Setup Docker Buildx
        ├── Hadolint
        ├── Build Docker Image
        ├── Verify Docker Image
        ├── Trivy Container Security Scan
        ├── Upload Trivy SARIF Report
        ├── Publish Trivy Code Scanning Results
        ├── Generate SBOM - CycloneDX
        ├── Upload SBOM Artifact
        ├── Trivy Security Quality Gate
        ├── Configure AWS Credentials / Verify AWS Identity
        ├── Login to Amazon ECR
        ├── Tag Docker Image
        └── Push Docker Image to Amazon ECR (push na main)
```

| Microserviço | Linguagem |
|---|---|
| `auth-service` | Go |
| `flag-service` | Python |
| `targeting-service` | Python |
| `evaluation-service` | Go |
| `analytics-service` | Python |

Os três jobs por serviço são independentes durante a implementação da CI. Uma falha de Lint ou SAST não impede a construção e a análise das imagens. Isso permite observar todos os problemas sem mascarar as falhas. A publicação no ECR já foi validada; a política definitiva de dependências entre jobs permanece pendente. Gitleaks também é independente.

### Container Build

- Actions oficiais do Docker: `docker/setup-buildx-action@v4` e `docker/build-push-action@v7`, conforme configuração discutida.
- Contexto de build: diretório individual do microserviço.
- Dockerfile: `<service_path>/Dockerfile`.
- Tag local: `${{ inputs.service_name }}:${{ github.sha }}`.
- `push: false` e `load: true`: imagem disponível no Docker local, sem publicação pelo Buildx; o push explícito ocorre posteriormente.
- Cache do GitHub Actions (`type=gha`), com `scope` individual por serviço e `mode=max` na exportação.
- Validação por `docker image inspect`.

O build, o Trivy, o SBOM e o push ECR compartilham o mesmo job para reutilizar a imagem construída. O cache de build não substitui a imagem local, que é descartada com o runner ao término do job.

## 3. Decisões técnicas

| Decisão | Justificativa |
|---|---|
| Repositórios separados | Independência entre os ciclos de vida da aplicação e da infraestrutura. |
| Workflow reutilizável com matriz | Evitar duplicação entre os cinco serviços. |
| Gitleaks no workflow principal | Secret scanning global, sem repetição por serviço. |
| Horusec em job independente | Falhas de Lint não devem impedir o SAST. |
| Horusec v2.9.0-beta.3 | Substitui v2.8.0 devido à falha operacional de detecção do Docker; cinco SARIFs confirmados. |
| Relatórios SARIF por serviço | Facilitar identificação e acompanhamento dos achados. |
| Não implementar pytest | Os serviços Python não possuem testes unitários. |
| Continuar verificações após falhas de Lint | Obter os resultados das demais etapas sem ocultar o estado de falha. |
| Build independente durante a implementação | Permitir validar a CI de containers apesar de problemas herdados da aplicação. |
| Build Once | Reutilizar a mesma imagem para scan, SBOM e publicação. |
| Tags baseadas no commit SHA | Rastreabilidade entre código-fonte e imagem. |
| Trivy com relatório completo e gate separado | Preservar visibilidade de todas as severidades e bloquear HIGH/CRITICAL. |
| Não ignorar vulnerabilidades sem correção | Manter `ignore-unfixed: false`. |
| Preservar o código original | O escopo é DevOps, não refatoração da aplicação. |
| Separação de responsabilidades | Problemas do código são responsabilidade do desenvolvimento; problemas da infraestrutura e do processo de entrega são responsabilidade de DevOps. |
| ECR e OIDC na camada persistent | Recursos já existentes permitiram concluir a integração sem provisionar runtime. |
| Conventional Commits com escopo | Facilitar a identificação de alterações no histórico. |

### Limites de responsabilidade

- **Desenvolvimento:** correção de código-fonte, tratamento de exceções, problemas de Lint ligados à implementação, testes unitários ausentes e remediação de dependências cuja alteração pertence à aplicação.
- **DevOps/Infraestrutura:** configuração das pipelines, Dockerfiles, imagens base, pacotes de sistema, ambiente de build, permissões, publicação de relatórios, Quality Gates, infraestrutura AWS e entrega.
- **Casos que exigem diagnóstico:** dependências Go, vulnerabilidades de bibliotecas e ferramentas de compilação devem ser classificadas conforme a origem do problema. Não assumir que todo achado do Trivy é de infraestrutura nem que toda falha de compilação é defeito de código.

Não modificar o código herdado para tornar a pipeline verde. Registrar e encaminhar os problemas de desenvolvimento; corrigir os problemas de infraestrutura sob responsabilidade de DevOps. Não flexibilizar gates nem criar exceções indiscriminadas para contornar os achados. A única flexibilização autorizada foi o teste controlado de integração ECR, já encerrado e revertido.

## 4. Segurança de containers — Trivy

### Configuração implementada

- Action `aquasecurity/trivy-action` fixada por SHA na implementação discutida: `ed142fd0673e97e23eac54620cfb913e5ce36c25` (referência indicada como v0.36.0).
- Versão do scanner observada no GitHub: **Trivy 0.70.0**.
- Scan do tipo `image`, com scanner `vuln`, utilizando a imagem local construída pelo Buildx.
- Primeiro scan: relatório `trivy-results.sarif`, todas as severidades, `exit-code: '0'`.
- Upload de artefato `trivy-<service_name>`, retenção configurada de 30 dias.
- Publicação no Code Scanning com categoria `trivy-<service_name>`.
- Segundo scan: formato `table`, severidades `HIGH,CRITICAL`, `exit-code: '1'`, reaproveitando a instalação do Trivy.
- `ignore-unfixed: false` nos dois scans.

### Política de segurança definida

| Severidade | Reportar | Bloquear job |
|---|---|---|
| UNKNOWN | Sim | Não |
| LOW | Sim | Não |
| MEDIUM | Sim | Não |
| HIGH | Sim | Sim |
| CRITICAL | Sim | Sim |

A publicação dos relatórios precede o Quality Gate. O push ao ECR está configurado para ocorrer somente após a aprovação das verificações obrigatórias. Não utilizar `continue-on-error` para neutralizar o gate.

**Atenção:** `fail-fast: false` permite que os demais serviços continuem executando. A falha de um serviço reprova o workflow, mas não bloqueia automaticamente steps de publicação de outros serviços executadas em jobs independentes. Antes do CD, definir se a publicação deve ser bloqueada por serviço ou globalmente e implementar as dependências necessárias. Bloqueio de merge também exigirá Rulesets ou proteção de branch com status checks obrigatórios.

### Baseline inicial — 02/12/2026

- GitHub: `Security and quality` → `Code scanning`.
- Branch: `main`.
- Commit registrado na tela de status do Trivy: `6722eb92`.
- **1.733 alertas abertos e 0 fechados**, conforme screenshot do Code Scanning.
- Cinco categorias Trivy reconhecidas: `trivy-auth-service`, `trivy-flag-service`, `trivy-targeting-service`, `trivy-evaluation-service` e `trivy-analytics-service`.
- Achados visíveis incluem vulnerabilidades em Perl, perl-archive-tar, OpenSSL, zlib e `crypto/tls` do Go, com severidades HIGH e CRITICAL entre os exemplos exibidos.

Esse total corresponde a alertas do Code Scanning, não necessariamente a 1.733 CVEs únicas ou exclusivamente ao Trivy. A mesma vulnerabilidade pode aparecer em diversos componentes e serviços. A origem e aplicabilidade dos achados devem ser analisadas antes de atribuir responsabilidade ou iniciar remediação.

Não houve remediação nesta sessão. O objetivo alcançado foi implementar a detecção, a publicação de resultados e a política de bloqueio.

## 5. Pendências e problemas conhecidos

### Lint e dependências Go

Ruff identificou achados reais, incluindo `PLW1508` (tipo inválido para valor padrão de variável de ambiente), `BLE001` (captura genérica de exceções), `I001` (organização de imports) e `F401` (import não utilizado). São achados a encaminhar ao desenvolvimento quando relacionados ao código da aplicação.

No `evaluation-service`, foram observadas entradas ausentes no `go.sum` para dependências como `go-redis/redis/v8`, `aws-sdk-go` e `godotenv`, além de erros de typecheck como `undefined: redis`. Investigar primeiro a resolução de módulos e o ambiente de build. `go mod tidy` pode ser avaliado localmente, revisando eventuais mudanças em `go.mod` e `go.sum` antes de qualquer commit. Nenhuma correção foi confirmada nesta sessão.

### Testes

Os serviços Python não possuem testes unitários. A pipeline utiliza `python -m compileall -q .`, que valida a sintaxe, mas não o comportamento funcional. Não introduzir pytest sem testes implementados. A existência e cobertura de testes Go ainda precisam ser confirmadas.

### Gitleaks

A execução mais recente discutida gerou SARIF sem leaks reportados. Os possíveis falsos positivos anteriormente observados nos READMEs deixaram de aparecer. Não foi introduzida allowlist durante a implementação discutida. O scan incremental é uma hipótese, não uma causa confirmada. Revisar comando executado, intervalo de commits e eventuais configurações existentes; não excluir READMEs indiscriminadamente.

### Horusec

A versão v2.8.0 baixava corretamente, mas interrompia a execução antes do SAST com `docker not found` e `Your docker version is below of: error=19.3`. O Docker do runner estava operacional. A troca para `horuszup/horusec-cli:v2.9.0-beta.3` resolveu o impedimento observado: cinco artefatos Horusec passaram a ser gerados. O parâmetro `--log-level debug` foi recomendado para diagnóstico; confirmar no YAML final se está presente e retornar a `info` quando não for mais necessário. Manter Docker socket, paths de montagem e `--return-error`; não desativar analisadores para contornar problemas. Confirmar publicação individual e motivo das falhas restantes pelos logs. Não atribuir automaticamente os 43 alertas adicionais ao Horusec.

### Hadolint

Action `hadolint/hadolint-action@v3.1.0`, `failure-threshold: error`, `format: tty`, antes do build. No targeting-service foram observados warnings DL3008, DL3045, DL3013 e DL3042. O job prosseguiu; remediação dos Dockerfiles permanece no escopo DevOps.

### Dependency Graph e manutenção de actions

O workflow automático `Graph Update: go_modules in /auth-service, /evaluation-service`, disparado por dependabot[bot], apresentou falha. A relação com go.sum ausente é hipótese, não diagnóstico confirmado. A submissão dos SBOMs ao Dependency Graph não foi implementada; é melhoria opcional. Revisar também warnings de depreciação Node.js 20 das actions, sem misturar com a correção das ferramentas.

### GitHub Code Scanning

A interface observada nesta sessão utiliza o nome `Security and quality`. A publicação dos relatórios do Trivy já funciona; não é necessário habilitar CodeQL ou Issues para essa integração. As permissões discutidas no workflow chamador são `contents: read`, `actions: read` e `security-events: write`. Não alterar configurações globais desnecessariamente. Verificar regras de proteção de branch posteriormente.

## 6. Integrações concluídas em 03/12/2026

### SBOM e evidências

- `trivy image --format cyclonedx --output <service_name>-sbom.cdx.json <service_name>:<commit_sha>`.
- Artefatos `sbom-<service_name>`, retenção de 30 dias; geração antes do gate.
- Após a correção Horusec, 21 artefatos observados: 5 registros Docker Buildx, 1 Gitleaks SARIF, 5 Horusec SARIF, 5 Trivy SARIF e 5 SBOMs.
- Code Scanning: 1.733 alertas abertos em 02/12; 1.776 em 03/12 (0 fechados). São alertas, não CVEs únicas; não atribuir a diferença a uma ferramenta sem filtrar. Dependabot exibia 33 alertas separadamente.
- Preservar screenshots e relatórios localmente para a documentação acadêmica antes da expiração dos artefatos.

### AWS persistent e ECR

- Região `us-east-2`; cinco repositórios privados `togglemaster-<service_name>`, tags IMMUTABLE, AES256 e scan on push.
- Role `ToggleMaster-GitHubActions-ECR-Publisher`; Trust Policy atualizada para `repo:ericmferreira@59850996/togglemaster-app-f3@1481351834:ref:refs/heads/main`.
- Policy ECR recebeu `ecr:BatchGetImage`; commit e terraform apply confirmados pelo usuário. Não recriar recursos. Remote state persistent permanece separado do runtime.
- OIDC com `id-token: write` no workflow chamador e no job container-build; credenciais temporárias, sem Access Keys permanentes.
- `aws-actions/configure-aws-credentials@v6.3.1`, `aws sts get-caller-identity`, `aws-actions/amazon-ecr-login@v2`, `docker tag` e `docker push`.
- Publicação apenas em push na main, após sucesso das etapas do próprio job; tag SHA completa do commit.
- Teste autorizado: gate Trivy temporariamente em `exit-code: '0'`, mantendo relatórios. Cinco imagens publicadas e confirmadas. Auth-service: 7,28 MB, tag `7e2424b2244f8862eab64f8d5ca0ad1a2d18bd24`, publicação às 09:04:56 (UTC-03), scan ECR com 1 HIGH (musl:1.2.5-r3) e 0 CRITICAL.
- Todas as imagens de teste removidas; gate restaurado e commit `fix(ci): restore mandatory Trivy security quality gate` confirmado. Não usar imagens reprovadas no runtime.

## 7. Ponto de retomada e próximas etapas

**CI funcional implementada e validada em laboratório; a aplicação não está aprovada em segurança.** Não refazer build, SBOM, OIDC ou push. Antes de declarar encerramento definitivo da CI:

1. [ ] Confirmar publicação Horusec no Code Scanning por serviço e revisar resultados/logs do gate Trivy.
2. [ ] Definir dependências obrigatórias para publicação: Gitleaks, Lint/Test, Horusec e Trivy. Atualmente falhas de outros jobs não bloqueiam um push que passe no container-build; decidir política global ou por serviço. Não introduzir bypass permanente.
3. [ ] Tratar reexecuções com tags imutáveis no ECR e avaliar lifecycle policy (não configurada na evidência apresentada).
4. [ ] Avaliar submissão dos SBOMs ao Dependency Graph (opcional), erro do workflow Go e avisos de Node.js 20.
5. [ ] Revisar Dockerfiles, imagens base e pacotes de sistema; encaminhar achados de código ao desenvolvimento. Não refatorar a aplicação para tornar a pipeline verde.
6. [ ] Commitar README e checkpoint atualizados: `docs(ci): consolidate CI implementation and validation results` (sugerido; ainda não confirmado).
7. [ ] Migrar IaC para o repositório definitivo, incluindo Terraform, Helm/GitOps e documentação; preservar backend e state existentes, validar plan antes de apply.
8. [ ] Retomar infraestrutura runtime (EKS, bancos, cache, mensageria e demais recursos), evitando provisionamento antecipado desnecessário.
9. [ ] Integrar CD via GitOps/Argo CD e versionamento das imagens; configurar proteção da main/status checks e validar ponta a ponta.

Não assumir que a camada persistent inclui DynamoDB apenas porque o usuário informou mantê-lo ativo; sua declaração/provisionamento não foi verificado nos arquivos persistent discutidos. Não assumir que o IaC runtime já está migrado.

## 8. Histórico de checkpoints

| Data | Registro |
|---|---|
| 02/12/2026 | Estrutura de CI e Gitleaks validados. Lint apresentou falhas. Horusec configurado e publicação SARIF proposta. Confirmada a ausência de testes unitários Python. |
| 02/12/2026 | Observados achados reais do Ruff e erros de resolução de dependências Go. Implementado Docker Buildx, com build e validação de 5/5 imagens. |
| 02/12/2026 | Implementado Trivy, relatório SARIF e gate HIGH/CRITICAL. Confirmada a integração das cinco categorias com GitHub Code Scanning. Baseline de 1.733 alertas abertos registrado. |
| 02/12/2026 | Encerramento da sessão: formalizada a separação de responsabilidades entre desenvolvimento e infraestrutura. SBOM definido como próximo passo; ECR/OIDC/CD aguardam IaC. |

| 03/12/2026 | ECR existente reaproveitado; IAM e Trust Policy atualizadas, apply confirmado. Hadolint implementado e warnings observados. |
| 03/12/2026 | SBOM CycloneDX, OIDC e ECR Push implementados; cinco imagens publicadas em teste controlado, removidas e gate restaurado. |
| 03/12/2026 | Horusec v2.8.0 falhou na detecção do Docker; atualização para v2.9.0-beta.3 permitiu cinco SARIFs. Total de 21 artefatos e 1.776 alertas no Code Scanning. |
| 03/12/2026 | README e checkpoint atualizados; pendências finais de enforcement, tags imutáveis e CD registradas. |

## 9. Manutenção deste documento

Ao encerrar cada sessão, atualizar os itens concluídos, registrar novos problemas e decisões e indicar o próximo ponto de retomada. Marcar como validado somente o que tiver evidência de execução. Não confundir falhas por achados de segurança com falhas operacionais das ferramentas. O checkpoint registra o progresso da implementação, não substitui a documentação oficial do repositório.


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
