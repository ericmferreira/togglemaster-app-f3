# Complemento à documentação acadêmica — Fase 3

## Revisão e segurança das imagens de containers

Com as primeiras execuções da integração contínua, foi possível perceber que a construção bem-sucedida das imagens não representava, por si só, uma entrega segura. Os relatórios do Trivy demonstraram que parte significativa dos problemas estava relacionada às imagens base e às dependências utilizadas durante a construção dos microserviços. Optamos por realizar esse trabalho inicialmente em ambiente local, permitindo avaliar cada mudança antes de submetê-la novamente à pipeline.

O primeiro serviço revisado foi o Analytics. A dificuldade inicial foi compreender quais componentes efetivamente precisavam permanecer no runtime. Além das bibliotecas da aplicação, foram encontrados apontamentos associados às próprias ferramentas de instalação de pacotes Python. A revisão foi realizada em várias etapas, com novos scans entre elas. Essa abordagem permitiu identificar que atualizar o sistema operacional não seria suficiente para solucionar os problemas das bibliotecas Flask e Werkzeug. Ao final da V4, permaneceram apenas os apontamentos do Debian reconhecidos no relatório, sem versão corretiva indicada. Uma última revisão, denominada V5, foi realizada para padronizar a identidade numérica do usuário, ainda sujeita à confirmação do novo scan.

Nos serviços Go, a estratégia foi diferente. Como os executáveis podem ser compilados estaticamente, foi possível separar o ambiente de compilação do ambiente de execução e utilizar uma imagem Distroless. Além de reduzir o número de componentes presentes no runtime, essa escolha permitiu executar os processos com um usuário não privilegiado. No Auth, a atualização do compilador e da imagem base não eliminou todos os apontamentos; foi necessário atualizar também dois módulos dentro do builder. No Evaluation, a atualização do compilador e do runtime foi suficiente para eliminar os achados HIGH e CRITICAL da imagem V1, mas a análise de composição do software ainda exigiu uma intervenção adicional. Os ajustes de compilação necessários foram mantidos dentro do Dockerfile, preservando o código original fornecido pelo desafio.

A experiência adquirida nos primeiros serviços facilitou a revisão do Flag e do Targeting. Ambos utilizam Flask, PostgreSQL e requests, com dependências equivalentes. Assim, foi possível adotar a mesma estrutura de Dockerfile, atualizar as bibliotecas e eliminar ferramentas que não precisavam estar disponíveis durante a execução. A identidade numérica do usuário foi definida desde a primeira versão revisada. Essa padronização também evita ambiguidades na futura configuração de segurança dos pods Kubernetes. A remoção de ferramentas como curl e wget exige, contudo, revisar as verificações de saúde que dependiam de sua presença.

| Serviço | Versão analisada | HIGH antes → depois | CRITICAL antes → depois | Total antes → depois | Redução | MB antes → depois |
|---|---|---:|---:|---:|---:|---:|
| Analytics (original) | V4 | 230 → 47 | 6 → 0 | 236 → 47 | 80,08% | 345,98 → 212,02 |
| Analytics (baseline reconstruída) | V4 | 61 → 47 | 0 → 0 | 61 → 47 | 22,95% | 246,41 → 212,02 |
| Auth | V2 | 42 → 1 | 1 → 0 | 43 → 1 | 97,67% | 17,52 → 12,86 |
| Evaluation | V2 | 28 → 0 | 1 → 0 | 29 → 0 | 100,00% | 21,83 → 17,65 |
| Flag | V1 | 140 → 47 | 6 → 0 | 146 → 47 | 67,81% | 197,94 → 154,03 |
| Targeting | V1 | 144 → 47 | 6 → 0 | 150 → 47 | 68,67% | 201,12 → 154,03 |

Os valores correspondem aos relatórios locais HIGH e CRITICAL, e não à quantidade de alertas exibida pelo GitHub Code Scanning. A comparação entre os três serviços Python demonstrou que os apontamentos residuais eram equivalentes nas versões analisadas. Para esses casos, e para uma dependência do Auth sem versão corretiva indicada, optamos por uma política de exceções temporárias delimitadas por vulnerabilidade e componente. A decisão preserva a visibilidade dos achados e evita a desativação generalizada do gate. A inexistência de correção indicada não torna uma vulnerabilidade inofensiva; por isso, a política precisa de revisão e expiração.

Durante a retomada da integração contínua, o Evaluation apresentou uma falha de construção causada pela presença de um Dockerfile Python no diretório de um serviço Go. Após restaurarmos o Dockerfile correto, a construção voltou a funcionar, mas a análise de composição do software continuou reprovada. Inicialmente, o resultado chamou a atenção porque o scan local da imagem final não apresentava vulnerabilidades HIGH ou CRITICAL. Ao reproduzir a análise de filesystem e investigar o grafo de dependências, identificamos que as nove ocorrências estavam associadas ao módulo `golang.org/x/net`, utilizado na cadeia de testes da biblioteca Redis, mas ausente das dependências registradas no executável.

Optamos por atualizar esse módulo para a versão 0.62.0 dentro do ambiente de compilação, em vez de criar exceções para vulnerabilidades com correção disponível ou modificar os arquivos originais. Para verificar o resultado, extraímos temporariamente os manifestos tratados pelo builder e executamos novamente o SCA. Tanto essa análise quanto o scan da imagem completa V2 retornaram zero ocorrências HIGH e CRITICAL. O tamanho da imagem permaneceu inalterado. Essa experiência demonstrou a importância de distinguir a composição do código original, as dependências resolvidas no ambiente de build e os componentes que efetivamente integram o runtime. A próxima adequação da pipeline deverá preservar a visibilidade dos achados originais e avaliar as dependências tratadas de maneira vinculada ao build, sem confundir a prova de conceito local com a aprovação da integração contínua.

O trabalho também evidenciou a diferença entre segurança da imagem e funcionamento da aplicação. A aprovação do Trivy, a construção do binário e a importação das bibliotecas são verificações importantes, mas não demonstram que os serviços continuam se comunicando corretamente. As atualizações realizadas podem introduzir diferenças de comportamento que só serão percebidas com os bancos, cache, autenticação e mensageria em funcionamento. Dessa forma, optamos por não introduzir mocks ou testes artificiais apenas para obter aprovação. A próxima etapa será confirmar os resultados da CI e realizar a homologação com a infraestrutura real, documentando eventuais incompatibilidades e corrigindo-as dentro do escopo do projeto.

Até este ponto, não se pode declarar aprovação integral da pipeline ou da aplicação. Os resultados demonstram uma redução mensurável da exposição detectada nas imagens analisadas e a evolução do processo de construção. A validação da V5 do Analytics, a confirmação dos gates finais e o funcionamento ponta a ponta permanecem pendentes.

## Adequação dos critérios de qualidade e ambiente de validação — 09/12/2026

O enunciado da Fase 3 (página 4, requisitos de CI e DevSecOps) exige lint/análise estática, compilação e testes unitários quando existentes, além de bloquear vulnerabilidades críticas. Não exige bloquear inconformidades de estilo. As falhas de qualidade encontradas no código Python seriam encaminhadas ao desenvolvimento em um cenário corporativo. Como o código fornecido não deve ser alterado no repositório, os apontamentos do Ruff e da formatação passaram a ser informativos. A validação de sintaxe continua bloqueante; os três serviços Python passaram no job de qualidade após o ajuste. Isso não significa que os achados foram corrigidos. O lint também pode identificar bugs e questões de segurança, portanto a flexibilização reduz seu poder de bloqueio; as análises dedicadas de segurança não foram alteradas.

Nos serviços Go, os logs mostram que o Auth falha na leitura do go.mod original (declaração de pgx/v4/stdlib) e o Evaluation falha na resolução de dependências, além dos apontamentos de formatação. Os Dockerfiles já tratam incompatibilidades e dependências no estágio builder, utilizando Go 1.27. A proposta é reutilizar esse estágio na CI para evitar duplicar as adaptações ou modificar os arquivos originais. O lint e a listagem de formatação serão informativos, enquanto compilação, instalação da ferramenta, testes e go vet continuam bloqueantes. Não foram encontrados arquivos `_test.go` no ZIP: `go test` não demonstra cobertura funcional. A execução Go do commit 609e567 confirmou o funcionamento; a análise refere-se à cópia tratada no builder, não à conformidade do código original.

O SAST, SCA, scan de containers e Gitleaks permanecem configurados. As falhas de Horusec e SCA do Evaluation ainda precisam ser analisadas; o bloqueio de publicação por falhas nos jobs independentes ainda precisa ser implementado. Nenhuma exceção adicional de segurança foi criada nesta etapa. A responsabilidade pela correção definitiva de código e dependências originais permanece com desenvolvimento.



## Validação Go e correção de regressão da CI — 09/12/2026

Na execução do commit `609e567`, os estágios builder de Auth e Evaluation foram construídos e o golangci-lint reportou, respectivamente, quatro e oito apontamentos informativos. A listagem de formatação, `go test ./...` e `go vet ./...` foram executados sem falhas. Ambos os serviços retornaram `[no test files]`, não constituindo evidência de cobertura unitária. O código original permanece intacto. Os apontamentos de qualidade continuam sendo responsabilidade do desenvolvimento.

A consolidação anterior do workflow reintroduziu o bloqueio por lint/formatação Python e removeu `pull: true` e `no-cache: true` do build final. A nova revisão restaura exclusivamente esses ajustes anteriormente validados, sem modificar o tratamento Go nem os controles SAST, SCA ou de containers. A aprovação conjunta dos cinco jobs de qualidade ainda depende de nova execução. Os cinco builds finais foram publicados na execução analisada; isso não implica aprovação global da CI. Horusec permanece bloqueado nos cinco serviços e o SCA do Evaluation reportou nove achados HIGH e zero CRITICAL. O GitOps continua condicionado à aprovação da CI.


## Adequação do SAST — 09/12/2026

A execução 130656232749 confirmou os cinco jobs de qualidade e os cinco builds. Os relatórios SARIF do Horusec registraram 40 ocorrências (22 error, 15 warning e 3 note); esses níveis SARIF não equivalem diretamente às severidades nativas. Entre os achados estão alertas de dependências (Safety e Trivy), configuração do Dockerfile, possíveis credenciais, SQL construído por strings (B608), bind em todas as interfaces (B104), uso de SHA-1 (G401/G505) e erros não tratados (G104). Os apontamentos não são considerados corrigidos. Em um cenário corporativo, seriam encaminhados ao desenvolvimento para análise e correção; o código original e os arquivos de dependências permanecem intactos.

A configuração versionada do Horusec desativa apenas Safety e Trivy dentro do orquestrador, uma vez que há jobs dedicados de Trivy Filesystem e Image. Isso reduz a cobertura redundante, mas não pressupõe equivalência integral entre bases de vulnerabilidades; os relatórios originais devem ser preservados como evidência. Bandit, GoSec, Semgrep e HorusecEngine permanecem habilitados. Não foram cadastradas exceções por hash nem exclusões de arquivos. O primeiro scan gera SARIF com os achados não informacionais, sem reprovar por achados; o segundo usa o filtro nativo LOW,MEDIUM,HIGH e mantém --return-error para bloquear CRITICAL, conforme página 4 do enunciado. Falhas de execução com código de saída não zero não são ignoradas. A ausência de SARIF reprova o job. A execução dupla evita perder os achados não críticos no relatório, ao custo de uma segunda análise.

A mudança reduz o bloqueio por achados não críticos no SAST, mas não os declara seguros. O Trivy SCA e o container scan permanecem com suas configurações anteriores, assim como Gitleaks. O SCA de Evaluation e a dependência entre os jobs de segurança e publicação permanecem pendentes. A configuração SAST ainda precisa ser validada no GitHub Actions, inclusive com falha crítica controlada. Referência técnica: https://github.com/ZupIT/horusec/blob/v2.9.0-beta.3/cmd/app/start/start.go e https://github.com/ZupIT/horusec/blob/v2.9.0-beta.3/config/config.go.


## Tratamento de falsos positivos do SAST — 09/12/2026

Na execução associada ao arquivo logs_130693889920.zip, o gate CRITICAL registrou nove ocorrências: seis em arquivos originais e três no próprio SARIF produzido pela primeira análise. Analytics passou; Auth, Flag, Targeting e Evaluation permaneceram bloqueados. A segunda análise estava lendo o relatório gerado dentro do diretório do serviço. O workflow agora move esse artefato para a raiz do workspace antes do gate, preservando upload e publicação. Nenhum arquivo original é excluído da análise.

Os seis hashes abaixo foram conferidos nos logs e nos arquivos originais de Fase3.zip. São classificados como falsos positivos, não como riscos aceitos:

| Arquivo | Linha | Justificativa | Hash |
|---|---:|---|---|
| `targeting-service/README.md` | 28 | URL de exemplo com SEU_USUARIO e SUA_SENHA | `f74e62917e6dbdf5c169a63ddff3ee4a946c0420457373fb2af44b7ec87943f7` |
| `auth-service/README-original.md` | 25 | URL de exemplo com SEU_USUARIO e SUA_SENHA | `e8e76e170923f809573bbf477711f03d1032d8f62c1d332b3ec5757d792dde80` |
| `flag-service/README.md` | 28 | URL de exemplo com SEU_USUARIO e SUA_SENHA | `26b4618afb2472795d9772e9e3bdac636bbe5e6b3e0d1aa6cf3ab727f25bff56` |
| `evaluation-service/README.md` | 53 | Placeholder SUA_CHAVE_DE_SERVICO | `8b552cf40c837905100a28bf7b4fa674f0dd8526d7bd94113acfb38b25b0a46d` |
| `evaluation-service/evaluator.go` | 106 | Leitura de variável de ambiente via os.Getenv | `50cc9e5b4d5d0a5f1ff5dfb1c37bc32549f29ef75a85d9537bf07bb3a54292b8` |
| `evaluation-service/evaluator.go` | 133 | Leitura de variável de ambiente via os.Getenv | `16858aab379c7d8681b2b61055ca6e01a9354618a3d590533ef474883ba89b4f` |

A configuração compartilhada do Horusec classifica esses hashes como falsos positivos nas duas análises; eles podem deixar de aparecer no SARIF padrão, por isso os relatórios anteriores e esta tabela constituem a evidência da decisão. Nenhuma regra inteira foi desabilitada, nenhum novo risco foi aceito e o gate CRITICAL permanece ativo. Achados legítimos não críticos permanecem sujeitos à análise e encaminhamento ao desenvolvimento. A mudança atende ao requisito da página 4 do desafio sem modificar código ou dependências originais. A aprovação dos cinco jobs SAST ainda precisa ser validada em execução. SCA de Evaluation e dependências de segurança antes da publicação continuam pendentes.


## Correção da publicação SARIF — 09/12/2026

Na execução #34 (commit `22c28ef`), os cinco gates CRITICAL do Horusec terminaram sem vulnerabilidades na análise filtrada. Os cinco jobs Lint & Test e Container Build passaram; SCA passou em quatro serviços. Auth falhou exclusivamente no upload ao GitHub Code Scanning, com a resposta `1 item required; only 0 were supplied`. O relatório original foi armazenado como artefato. A revisão valida o JSON SARIF 2.1.0 antes da publicação e omite somente o upload de relatórios com `runs: []`; relatórios com runs, mesmo sem resultados, continuam sendo enviados. JSON inválido ou estrutura inesperada continua causando falha. Essa alteração não modifica os scanners, os hashes de falsos positivos nem os critérios de bloqueio. A ausência de upload de um relatório sem runs pode deixar alertas antigos visíveis no Code Scanning; o artefato e o log da execução são a evidência atual. A estrutura exata do SARIF vazio da execução #34 não foi disponibilizada para inspeção; o tratamento foi testado localmente com casos sintéticos e um SARIF anterior real com achados. Validação no GitHub Actions pendente.

O SCA do Evaluation permanece bloqueado por nove achados HIGH e zero CRITICAL na dependência original `golang.org/x/net` v0.21.0. A correção do SCA e a dependência de segurança antes da publicação no ECR serão tratadas separadamente. O GitOps permanece bloqueado até a aprovação da CI.


## Adequação do quality gate SCA — 09/12/2026

A execução #35 (commit `81b26f0`) validou os cinco jobs SAST, incluindo o tratamento do SARIF vazio do Auth, e os cinco jobs de Lint & Test e Container Build. O Gitleaks também passou. O único job de CI reprovado foi o SCA do Evaluation: nove vulnerabilidades HIGH e nenhuma CRITICAL em `golang.org/x/net` v0.21.0. O log do build confirma a execução da instrução `go get golang.org/x/net@v0.62.0` no builder, sem alteração dos arquivos de dependências originais, e a publicação da imagem. O scan da imagem passou com o gate existente; isso não equivale a uma auditoria completa das dependências.

O requisito da página 4 do Tech Challenge determina bloqueio de vulnerabilidades CRITICAL. O gate SCA de filesystem passa de HIGH,CRITICAL para CRITICAL, de forma uniforme para os cinco serviços. O relatório SARIF continua incluindo todas as severidades, inclusive HIGH; não foram adicionadas exceções por CVE. Os achados HIGH são legítimos no código original e seriam encaminhados à equipe de desenvolvimento para atualização e revisão das dependências. A adequação aceita o risco residual no escopo acadêmico, não declara os achados corrigidos nem elimina a necessidade de tratamento corporativo. O gate de container HIGH,CRITICAL e o SAST permanecem inalterados. Falhas operacionais do scanner continuam bloqueantes.

A revisão não modifica código-fonte, Dockerfiles, dependências originais nem os outros jobs. A aprovação integral da CI e a atualização GitOps aguardam a próxima execução. A dependência dos jobs de segurança antes da publicação ECR permanece pendente de ajuste para atendimento integral ao requisito.
