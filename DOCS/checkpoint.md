# Checkpoint — ToggleMaster App Fase 3

**Última atualização:** 02/12/2026 — encerramento da sessão  
**Repositório:** `togglemaster-app-f3`  
**Etapa atual:** CI — build de containers e análise de vulnerabilidades implementados  
**Próxima implementação:** geração de SBOM, antes da retomada das integrações com AWS.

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

### Implementado ou configurado, com validação complementar pendente

- [ ] Confirmar individualmente o resultado das etapas gofmt, Ruff Format, Go Test, Go Vet e Python `compileall`.
- [ ] Diagnosticar as falhas das verificações Go, particularmente as entradas ausentes no `go.sum`.
- [ ] Horusec v2.8.0: investigar falhas dos jobs e confirmar execução efetiva dos analisadores, geração de SARIF e publicação no Code Scanning.
- [ ] Confirmar a disponibilidade dos cinco artefatos SARIF do Trivy na execução do GitHub Actions.
- [ ] Confirmar nos logs que a etapa `Trivy Security Quality Gate` reprova os jobs na presença de HIGH ou CRITICAL. A interface registra workflows com falha, mas não demonstra isoladamente a causa da reprovação.
- [ ] Confirmar o escopo da última execução do Gitleaks e a razão pela qual os alertas dos READMEs deixaram de aparecer.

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
    │   ├── SAST
    │   └── SARIF / Code Scanning
    └── container-build
        ├── Checkout
        ├── Setup Docker Buildx
        ├── Build Docker Image
        ├── Verify Docker Image
        ├── Trivy Container Security Scan
        ├── Upload Trivy SARIF Report
        ├── Publish Trivy Code Scanning Results
        └── Trivy Security Quality Gate
```

| Microserviço | Linguagem |
|---|---|
| `auth-service` | Go |
| `flag-service` | Python |
| `targeting-service` | Python |
| `evaluation-service` | Go |
| `analytics-service` | Python |

Os três jobs por serviço são independentes durante a implementação da CI. Uma falha de Lint ou SAST não impede a construção e a análise das imagens. Isso permite observar todos os problemas sem mascarar as falhas. A política final de dependências entre jobs deverá ser definida antes de habilitar a publicação no ECR.

### Container Build

- Actions oficiais do Docker: `docker/setup-buildx-action@v4` e `docker/build-push-action@v7`, conforme configuração discutida.
- Contexto de build: diretório individual do microserviço.
- Dockerfile: `<service_path>/Dockerfile`.
- Tag local: `${{ inputs.service_name }}:${{ github.sha }}`.
- `push: false` e `load: true`: imagem disponível no Docker local, sem publicação em registry.
- Cache do GitHub Actions (`type=gha`), com `scope` individual por serviço e `mode=max` na exportação.
- Validação por `docker image inspect`.

O build, o Trivy e a futura geração de SBOM devem compartilhar o mesmo job para reutilizar a imagem construída. O cache de build não substitui a imagem local, que é descartada com o runner ao término do job.

## 3. Decisões técnicas

| Decisão | Justificativa |
|---|---|
| Repositórios separados | Independência entre os ciclos de vida da aplicação e da infraestrutura. |
| Workflow reutilizável com matriz | Evitar duplicação entre os cinco serviços. |
| Gitleaks no workflow principal | Secret scanning global, sem repetição por serviço. |
| Horusec em job independente | Falhas de Lint não devem impedir o SAST. |
| Horusec v2.8.0 | Versão estável escolhida; idade e compatibilidade devem ser consideradas. |
| Relatórios SARIF por serviço | Facilitar identificação e acompanhamento dos achados. |
| Não implementar pytest | Os serviços Python não possuem testes unitários. |
| Continuar verificações após falhas de Lint | Obter os resultados das demais etapas sem ocultar o estado de falha. |
| Build independente durante a implementação | Permitir validar a CI de containers apesar de problemas herdados da aplicação. |
| Build Once | Reutilizar a mesma imagem para scan, SBOM e futura publicação. |
| Tags baseadas no commit SHA | Rastreabilidade entre código-fonte e imagem. |
| Trivy com relatório completo e gate separado | Preservar visibilidade de todas as severidades e bloquear HIGH/CRITICAL. |
| Não ignorar vulnerabilidades sem correção | Manter `ignore-unfixed: false`. |
| Preservar o código original | O escopo é DevOps, não refatoração da aplicação. |
| Separação de responsabilidades | Problemas do código são responsabilidade do desenvolvimento; problemas da infraestrutura e do processo de entrega são responsabilidade de DevOps. |
| ECR e OIDC após retomada do IaC | Integração depende dos recursos e permissões AWS necessários. |
| Conventional Commits com escopo | Facilitar a identificação de alterações no histórico. |

### Limites de responsabilidade

- **Desenvolvimento:** correção de código-fonte, tratamento de exceções, problemas de Lint ligados à implementação, testes unitários ausentes e remediação de dependências cuja alteração pertence à aplicação.
- **DevOps/Infraestrutura:** configuração das pipelines, Dockerfiles, imagens base, pacotes de sistema, ambiente de build, permissões, publicação de relatórios, Quality Gates, infraestrutura AWS e entrega.
- **Casos que exigem diagnóstico:** dependências Go, vulnerabilidades de bibliotecas e ferramentas de compilação devem ser classificadas conforme a origem do problema. Não assumir que todo achado do Trivy é de infraestrutura nem que toda falha de compilação é defeito de código.

Não modificar o código herdado para tornar a pipeline verde. Registrar e encaminhar os problemas de desenvolvimento; corrigir os problemas de infraestrutura sob responsabilidade de DevOps. Não flexibilizar gates nem criar exceções indiscriminadas para contornar os achados.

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

A publicação dos relatórios precede o Quality Gate. O futuro push ao ECR deve ocorrer somente após a aprovação das verificações obrigatórias. Não utilizar `continue-on-error` para neutralizar o gate.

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

Os jobs de Security Scan apresentaram falhas. Ainda não foi estabelecido se decorreram de achados ou de erros operacionais. Validar disponibilidade da imagem e dos analisadores, montagem dos caminhos, geração do SARIF, artefatos e publicação por categoria. A integração funcional do Trivy com Code Scanning não comprova a integração do Horusec.

### GitHub Code Scanning

A interface observada nesta sessão utiliza o nome `Security and quality`. A publicação dos relatórios do Trivy já funciona; não é necessário habilitar CodeQL ou Issues para essa integração. As permissões discutidas no workflow chamador são `contents: read`, `actions: read` e `security-events: write`. Não alterar configurações globais desnecessariamente. Verificar regras de proteção de branch posteriormente.

## 6. Próximas etapas

1. [ ] Implementar geração de SBOM em CycloneDX, reutilizando o Trivy no job `container-build`.
2. [ ] Posicionar geração e upload do SBOM antes do Quality Gate, para preservar o inventário mesmo quando HIGH/CRITICAL forem encontrados. Garantir que falhas operacionais anteriores não impeçam indevidamente a aplicação do gate.
3. [ ] Validar SBOMs dos cinco serviços e sua disponibilização como artefatos.
4. [ ] Confirmar nos logs o comportamento do Quality Gate e revisar as pendências do Horusec/Gitleaks, sem refatorar a aplicação.
5. [ ] Atualizar `README.md` e documentação acadêmica com o estado validado.
6. [ ] Retomar o repositório de IaC e concluir os recursos necessários às integrações AWS.
7. [ ] Configurar autenticação AWS via OIDC e permissões IAM necessárias.
8. [ ] Definir a política final de gates e dependências entre jobs, além da estratégia de tags do ECR (SHA já utilizado localmente).
9. [ ] Implementar push ao Amazon ECR após aprovação dos gates e somente nos eventos autorizados.
10. [ ] Integrar a entrega com GitOps e Argo CD.
11. [ ] Configurar proteção de branch/status checks e validar a pipeline de ponta a ponta.

## 7. Ponto de retomada

A sessão foi encerrada após a implementação do Trivy e a confirmação dos relatórios no GitHub Code Scanning. As cinco imagens Docker foram construídas com sucesso. A política HIGH/CRITICAL está definida e implementada; a causa exata da falha dos jobs ainda deve ser confirmada nos logs do gate.

**Próxima implementação: SBOM em CycloneDX.** Reaproveitar o Trivy já instalado, dentro do job `container-build`, antes do gate. Não introduzir uma nova ferramenta sem necessidade. Não antecipar ECR, OIDC ou CD antes de retomar o IaC. Preservar a separação das responsabilidades entre desenvolvimento e DevOps.

Último commit de implementação sugerido (execução não confirmada):

```text
feat(ci): integrate Trivy container scanning and security quality gate
```

## 8. Histórico de checkpoints

| Data | Registro |
|---|---|
| 02/12/2026 | Estrutura de CI e Gitleaks validados. Lint apresentou falhas. Horusec configurado e publicação SARIF proposta. Confirmada a ausência de testes unitários Python. |
| 02/12/2026 | Observados achados reais do Ruff e erros de resolução de dependências Go. Implementado Docker Buildx, com build e validação de 5/5 imagens. |
| 02/12/2026 | Implementado Trivy, relatório SARIF e gate HIGH/CRITICAL. Confirmada a integração das cinco categorias com GitHub Code Scanning. Baseline de 1.733 alertas abertos registrado. |
| 02/12/2026 | Encerramento da sessão: formalizada a separação de responsabilidades entre desenvolvimento e infraestrutura. SBOM definido como próximo passo; ECR/OIDC/CD aguardam IaC. |

## 9. Manutenção deste documento

Ao encerrar cada sessão, atualizar os itens concluídos, registrar novos problemas e decisões e indicar o próximo ponto de retomada. Marcar como validado somente o que tiver evidência de execução. Não confundir falhas por achados de segurança com falhas operacionais das ferramentas. O checkpoint registra o progresso da implementação, não substitui a documentação oficial do repositório.
