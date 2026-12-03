# ToggleMaster — Fase 3

Repositório da aplicação ToggleMaster, utilizado na Fase 3 do Tech Challenge da Pós-Tech em DevOps & Cloud Architecture.

## Objetivo

Implementar uma pipeline de CI/CD para os microserviços da aplicação, incorporando verificações de qualidade, segurança, construção e distribuição de imagens de containers e integração com GitOps.

O código-fonte foi fornecido pelo desafio. O foco deste projeto é a implementação dos processos DevOps, preservando a aplicação original sempre que possível.

## Microserviços

| Serviço | Linguagem |
|---|---|
| auth-service | Go |
| flag-service | Python |
| targeting-service | Python |
| evaluation-service | Go |
| analytics-service | Python |

As linguagens acima seguem a configuração da matriz do workflow.

## Estrutura do repositório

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
│   └── checkpoint.md
└── README.md
```

## Pipeline de CI/CD

A pipeline utiliza GitHub Actions e está organizada em dois workflows:

- `main-pipeline.yaml`: responsável pela orquestração, pelo secret scanning global e pela execução matricial dos cinco microserviços. É acionado em pushes e pull requests direcionados à branch `main`.
- `service-pipeline.yaml`: workflow reutilizável que recebe o nome, o caminho e a linguagem de cada serviço, executando as verificações correspondentes.

A matriz utiliza `fail-fast: false`, permitindo que os demais serviços continuem sendo avaliados quando um deles falhar. As verificações de qualidade e o SAST são executados em jobs independentes.

### Qualidade de código

| Verificação | Go | Python |
|---|---|---|
| Lint | golangci-lint | Ruff |
| Formatação | gofmt | Ruff |
| Testes | go test | Não implementados na aplicação |
| Análise estática adicional | go vet | — |
| Validação de sintaxe | Ferramentas Go | compileall |

A validação de sintaxe dos serviços Python não substitui testes unitários. As falhas de qualidade devem permanecer visíveis na pipeline.

### Segurança

- **Gitleaks:** identificação de possíveis segredos no repositório, executada globalmente.
- **Horusec:** análise estática de segurança (SAST) por microserviço, utilizando Docker.
- **SARIF:** formato previsto para armazenamento dos relatórios como artefatos e publicação no GitHub Code Scanning. A geração e publicação ainda precisam ser validadas.

## Infraestrutura e entrega

O provisionamento da infraestrutura é mantido em um repositório separado da aplicação, utilizando Terraform. A arquitetura de destino prevê Amazon EKS, Amazon ECR e serviços gerenciados da AWS para bancos de dados, cache e mensageria.

A construção e publicação das imagens, análise com Trivy, geração de SBOM, autenticação AWS via OIDC e integração com GitOps/Argo CD compõem as próximas etapas da implementação.

## Limitações conhecidas

- As etapas iniciais de Lint apresentaram falhas, ainda sujeitas a diagnóstico para distinguir problemas do código de problemas de configuração das ferramentas.
- Os microserviços Python não possuem testes unitários implementados.
- O Gitleaks apresentou possíveis falsos positivos em arquivos README.
- A execução do Horusec e a publicação dos resultados SARIF ainda não foram validadas.

## Acompanhamento

O estado detalhado da implementação, decisões e próximos passos estão registrados em [docs/checkpoint.md](docs/checkpoint.md).
