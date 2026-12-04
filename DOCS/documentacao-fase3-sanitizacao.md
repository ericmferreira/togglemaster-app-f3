# Complemento à documentação acadêmica — Fase 3

## Revisão e segurança das imagens de containers

Com as primeiras execuções da integração contínua, foi possível perceber que a construção bem-sucedida das imagens não representava, por si só, uma entrega segura. Os relatórios do Trivy demonstraram que parte significativa dos problemas estava relacionada às imagens base e às dependências utilizadas durante a construção dos microserviços. Optamos por realizar esse trabalho inicialmente em ambiente local, permitindo avaliar cada mudança antes de submetê-la novamente à pipeline.

O primeiro serviço revisado foi o Analytics. A dificuldade inicial foi compreender quais componentes efetivamente precisavam permanecer no runtime. Além das bibliotecas da aplicação, foram encontrados apontamentos associados às próprias ferramentas de instalação de pacotes Python. A revisão foi realizada em várias etapas, com novos scans entre elas. Essa abordagem permitiu identificar que atualizar o sistema operacional não seria suficiente para solucionar os problemas das bibliotecas Flask e Werkzeug. Ao final da V4, permaneceram apenas os apontamentos do Debian reconhecidos no relatório, sem versão corretiva indicada. Uma última revisão, denominada V5, foi realizada para padronizar a identidade numérica do usuário, ainda sujeita à confirmação do novo scan.

Nos serviços Go, a estratégia foi diferente. Como os executáveis podem ser compilados estaticamente, foi possível separar o ambiente de compilação do ambiente de execução e utilizar uma imagem Distroless. Além de reduzir o número de componentes presentes no runtime, essa escolha permitiu executar os processos com um usuário não privilegiado. No Auth, a atualização do compilador e da imagem base não eliminou todos os apontamentos; foi necessário atualizar também dois módulos dentro do builder. No Evaluation, a atualização do compilador e do runtime foi suficiente para eliminar os achados HIGH e CRITICAL registrados. Os ajustes de compilação necessários foram mantidos dentro do Dockerfile, preservando o código original fornecido pelo desafio.

A experiência adquirida nos primeiros serviços facilitou a revisão do Flag e do Targeting. Ambos utilizam Flask, PostgreSQL e requests, com dependências equivalentes. Assim, foi possível adotar a mesma estrutura de Dockerfile, atualizar as bibliotecas e eliminar ferramentas que não precisavam estar disponíveis durante a execução. A identidade numérica do usuário foi definida desde a primeira versão revisada. Essa padronização também evita ambiguidades na futura configuração de segurança dos pods Kubernetes. A remoção de ferramentas como curl e wget exige, contudo, revisar as verificações de saúde que dependiam de sua presença.

| Serviço | Versão analisada | HIGH antes → depois | CRITICAL antes → depois | Total antes → depois | Redução | MB antes → depois |
|---|---|---:|---:|---:|---:|---:|
| Analytics (original) | V4 | 230 → 47 | 6 → 0 | 236 → 47 | 80,08% | 345,98 → 212,02 |
| Analytics (baseline reconstruída) | V4 | 61 → 47 | 0 → 0 | 61 → 47 | 22,95% | 246,41 → 212,02 |
| Auth | V2 | 42 → 1 | 1 → 0 | 43 → 1 | 97,67% | 17,52 → 12,86 |
| Evaluation | V1 | 28 → 0 | 1 → 0 | 29 → 0 | 100,00% | 21,83 → 17,65 |
| Flag | V1 | 140 → 47 | 6 → 0 | 146 → 47 | 67,81% | 197,94 → 154,03 |
| Targeting | V1 | 144 → 47 | 6 → 0 | 150 → 47 | 68,67% | 201,12 → 154,03 |

Os valores correspondem aos relatórios locais HIGH e CRITICAL, e não à quantidade de alertas exibida pelo GitHub Code Scanning. A comparação entre os três serviços Python demonstrou que os apontamentos residuais eram equivalentes nas versões analisadas. Para esses casos, e para uma dependência do Auth sem versão corretiva indicada, optamos por uma política de exceções temporárias delimitadas por vulnerabilidade e componente. A decisão preserva a visibilidade dos achados e evita a desativação generalizada do gate. A inexistência de correção indicada não torna uma vulnerabilidade inofensiva; por isso, a política precisa de revisão e expiração.

O trabalho também evidenciou a diferença entre segurança da imagem e funcionamento da aplicação. A aprovação do Trivy, a construção do binário e a importação das bibliotecas são verificações importantes, mas não demonstram que os serviços continuam se comunicando corretamente. As atualizações realizadas podem introduzir diferenças de comportamento que só serão percebidas com os bancos, cache, autenticação e mensageria em funcionamento. Dessa forma, optamos por não introduzir mocks ou testes artificiais apenas para obter aprovação. A próxima etapa será confirmar os resultados da CI e realizar a homologação com a infraestrutura real, documentando eventuais incompatibilidades e corrigindo-as dentro do escopo do projeto.

Até este ponto, não se pode declarar aprovação integral da pipeline ou da aplicação. Os resultados demonstram uma redução mensurável da exposição detectada nas imagens analisadas e a evolução do processo de construção. A validação da V5 do Analytics, a confirmação dos gates finais e o funcionamento ponta a ponta permanecem pendentes.
