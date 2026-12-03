# Checkpoint — ToggleMaster App Fase 3

**Última atualização:** 02/12/2026  
**Repositório:** `togglemaster-app-f3`  
**Etapa atual:** CI — qualidade de código e segurança estática

## Objetivo deste documento

Registrar a evolução da implementação, as decisões tomadas, as validações realizadas e as pendências, permitindo retomar o projeto sem depender do histórico de conversas ou repetir etapas concluídas.

## 1. Estado da implementação

### Implementado e validado

- [x] Separação dos repositórios de aplicação e infraestrutura.
- [x] Estrutura inicial de GitHub Actions.
- [x] Workflow orquestrador `main-pipeline.yaml`.
- [x] Workflow reutilizável `service-pipeline.yaml`.
- [x] Execução matricial dos cinco microserviços.
- [x] Configuração de `fail-fast: false`.
- [x] Execução global do Gitleaks, com resultados disponíveis na execução do workflow.

### Configurado ou proposto, com validação pendente

- [ ] Setup de Go e Python por linguagem.
- [ ] golangci-lint e gofmt para serviços Go.
- [ ] Ruff Lint e Ruff Format para serviços Python.
- [ ] Execução de `go test ./...` e `go vet ./...`.
- [ ] Validação de sintaxe Python com `python -m compileall -q .`.
- [ ] Horusec v2.8.0 em job independente por serviço.
- [ ] Geração de relatório SARIF pelo Horusec.
- [ ] Upload do SARIF como artefato individual por serviço.
- [ ] Aplicação e validação da alteração proposta para publicação no GitHub Code Scanning.
- [ ] Aplicação e validação das condições propostas para continuar as verificações após falhas de Lint, sem ocultar o resultado negativo.

Os itens acima não representam funcionalidades comprovadamente operacionais. A última revisão dos workflows foi discutida, mas sua aplicação integral e execução bem-sucedida ainda não foram confirmadas.

## 2. Decisões técnicas

| Decisão | Justificativa |
|---|---|
| Repositórios separados | Independência entre os ciclos de vida da aplicação e da infraestrutura. |
| Workflow reutilizável com matriz | Evitar duplicação de configurações entre os cinco serviços. |
| Gitleaks no workflow principal | O secret scanning é global e não precisa ser repetido por serviço. |
| Horusec em job independente | Falhas de Lint não devem impedir a análise de segurança. |
| Horusec v2.8.0 | Utilização de uma versão estável; sua idade e compatibilidade devem ser consideradas durante a validação. |
| Relatórios SARIF por serviço | Facilitar a identificação e o acompanhamento dos achados. |
| Não implementar pytest | Os serviços Python não possuem testes unitários. |
| Preservar o código original | O escopo do desafio é DevOps, não a refatoração da aplicação. |
| Conventional Commits com escopo | Facilitar a identificação de alterações no histórico do projeto. |

## 3. Pendências e problemas conhecidos

### Lint

A execução inicial apresentou falhas nas etapas de Lint. Os logs precisam ser avaliados individualmente para distinguir erros de configuração, incompatibilidade de versões e achados reais no código-fonte.

Não assumir que todas as falhas exigem alterações na aplicação. Não desabilitar verificações silenciosamente. Uma eventual política de tolerância para problemas herdados deverá ser uma decisão explícita e documentada.

### Testes

Os serviços Python não possuem testes unitários implementados. A pipeline utiliza validação de sintaxe com `compileall`, que não verifica o comportamento funcional da aplicação.

A existência e cobertura de testes nos serviços Go ainda precisam ser confirmadas.

### Gitleaks

Foram identificados possíveis falsos positivos em arquivos README. Revisar os achados antes de estabelecer exceções específicas. Não excluir indiscriminadamente os arquivos de documentação.

### Horusec e Code Scanning

O job foi estruturado para executar o Horusec em Docker, gerar SARIF e armazenar o relatório como artefato. A publicação no Code Scanning foi proposta como etapa adicional.

Validar:

- [ ] Disponibilidade da imagem `horuszup/horusec-cli:v2.8.0` e execução dos analisadores.
- [ ] Montagem dos caminhos do projeto nos containers.
- [ ] Geração do SARIF inclusive quando são encontrados problemas de segurança.
- [ ] Upload de um artefato distinto para cada serviço.
- [ ] Permissões `security-events: write` no workflow chamador e reutilizável, conforme necessário.
- [ ] Disponibilidade do Code Scanning no repositório.
- [ ] Compatibilidade dos caminhos SARIF com os arquivos do repositório e publicação com categoria individual por serviço.

## 4. Próximas etapas

Ordem proposta de implementação, sujeita às decisões tomadas durante a evolução do projeto.

1. [ ] Validar as verificações de qualidade e segurança já configuradas.
2. [ ] Definir a política de Quality Gates para código herdado e vulnerabilidades.
3. [ ] Implementar o build das imagens Docker dos cinco microserviços.
4. [ ] Implementar análise de vulnerabilidades das imagens com Trivy.
5. [ ] Implementar geração e armazenamento de SBOM.
6. [ ] Implementar autenticação na AWS via OIDC.
7. [ ] Definir estratégia de versionamento e tags das imagens antes da publicação.
8. [ ] Implementar push das imagens para o Amazon ECR.
9. [ ] Integrar a entrega com GitOps e Argo CD.
10. [ ] Validar a pipeline de ponta a ponta.
11. [ ] Atualizar README e documentação acadêmica.

## 5. Ponto de retomada

Retomar pela execução do Horusec e validação da geração dos relatórios SARIF. Verificar se as alterações propostas na última revisão foram aplicadas aos dois workflows antes de avançar.

Analisar separadamente os erros de Lint. Não introduzir pytest nos serviços Python e não iniciar novas integrações antes de compreender os resultados das verificações atuais.

O próximo passo de implementação, após essa validação, será a construção das imagens Docker.

## 6. Histórico de checkpoints

| Data | Registro |
|---|---|
| 02/12/2026 | Estrutura de CI e Gitleaks validados. Lint apresentou falhas. Horusec configurado e publicação SARIF proposta, ambos pendentes de validação. Confirmada a ausência de testes unitários Python. |

## 7. Manutenção deste documento

Ao encerrar cada sessão de implementação, atualizar os itens concluídos, registrar novos problemas e decisões e indicar o próximo ponto de retomada. Marcar como validado somente o que tiver evidência de execução bem-sucedida.
