
# AcademyBugs - Quality Assurance | Exploratory Testing

Projeto de garantia de qualidade com foco em testes exploratórios, investigação de falhas, reprodução de defeitos, análise de impacto e documentação de evidências.

Falhas funcionais podem passar despercebidas quando a estratégia de testes se limita a roteiros previsíveis e comportamentos previamente conhecidos.

O projeto propõe uma abordagem investigativa, considerando a exploração da aplicação, a formulação de hipóteses, a análise de comportamentos inesperados e a classificação de possíveis defeitos.

## Objetivo do projeto

Investigar comportamentos de uma aplicação Web utilizando técnicas de testes exploratórios, buscando compreender possíveis inconsistências, suas condições de reprodução e seus impactos na experiência do usuário.

O projeto busca demonstrar competências em:

- Planejamento e estratégia de testes;
- Testes exploratórios;
- Testes funcionais manuais;
- Pensamento crítico e investigativo;
- Formulação de hipóteses;
- Identificação de comportamentos inesperados;
- Reprodução de defeitos;
- Análise de resultados esperados e observados;
- Classificação de severidade e prioridade;
- Análise de impacto no usuário e no negócio;
- Documentação de defeitos;
- Coleta de evidências;
- Comunicação de problemas;
- Identificação de oportunidades de prevenção de regressões.

## Sistema testado

**AcademyBugs**

https://academybugs.com/

Plataforma educacional que disponibiliza exemplos de defeitos e funcionalidades destinadas à prática de testes de software.

O ambiente permite explorar comportamentos funcionais e visuais, investigar inconsistências e desenvolver habilidades relacionadas à identificação e documentação de problemas.

A plataforma possui defeitos intencionais para fins educacionais.

Por esse motivo, os exemplos disponibilizados não devem ser apresentados como descobertas próprias sem investigação, reprodução e evidências.

## Escopo dos testes

| Área de investigação | Objetivo |
|---|---|
| Comportamento funcional | Identificar operações que não apresentam o resultado esperado |
| Interface Web | Investigar inconsistências visuais e de interação |
| Navegação | Avaliar a continuidade das operações |
| Informações apresentadas | Investigar possíveis divergências de dados |
| Experiência do usuário | Identificar comportamentos que dificultam a utilização |
| Reprodução de defeitos | Identificar condições necessárias para reproduzir uma falha |
| Documentação | Registrar comportamentos, impactos e evidências |

O escopo foi definido considerando situações que permitem desenvolver competências investigativas relevantes para atividades de qualidade de software.

Não fazem parte do escopo:

- Testes de carga e estresse;
- Testes de segurança e vulnerabilidades;
- Testes de API;
- Automação de interfaces Web;
- Validação direta de banco de dados;
- Investigação de código-fonte;
- Utilização de informações pessoais reais.

## Estratégia de testes

A estratégia foi elaborada considerando que nem todos os defeitos podem ser identificados exclusivamente por cenários previamente documentados.

Os testes exploratórios permitem combinar aprendizado, investigação, elaboração de hipóteses e execução de testes durante uma mesma atividade.

As abordagens contempladas incluem:

- Testes exploratórios;
- Testes funcionais manuais;
- Testes positivos e negativos;
- Investigação de comportamentos inesperados;
- Testes baseados em hipóteses;
- Análise de inconsistências;
- Reprodução de falhas;
- Classificação de defeitos;
- Planejamento de testes de regressão.

Os seis cenários documentados representam hipóteses iniciais de investigação baseadas nos exemplos publicados pela plataforma.

Esses cenários servem como ponto de partida e não limitam a exploração a um roteiro fechado.

### Critérios para direcionamento da investigação

A investigação considera:

- Relevância da funcionalidade;
- Impacto potencial para o usuário;
- Possibilidade de interrupção de uma operação;
- Comportamentos inesperados;
- Inconsistências nas informações;
- Facilidade ou dificuldade de reprodução;
- Existência de alternativas para continuar a operação;
- Potencial de regressão.

O objetivo não é simplesmente encontrar a maior quantidade possível de bugs, mas compreender os problemas e produzir informações úteis para sua análise e resolução.

## Testes exploratórios

Testes exploratórios são uma abordagem em que o aprendizado sobre o sistema, a elaboração dos testes e sua execução acontecem de maneira integrada.

Diferentemente de uma execução limitada a casos previamente definidos, essa abordagem permite adaptar a investigação conforme novos comportamentos são observados.

Durante uma sessão exploratória, o QA pode identificar situações que não foram consideradas no planejamento inicial e formular novas hipóteses de testes.

### Sessões exploratórias

Foram planejadas duas sessões de testes exploratórios.

A estrutura das sessões considera:

- Objetivo da investigação;
- Escopo;
- Tempo destinado à exploração;
- Funcionalidades investigadas;
- Hipóteses de testes;
- Comportamentos observados;
- Tentativas de reprodução;
- Evidências coletadas;
- Possíveis defeitos;
- Novas oportunidades de cobertura;
- Conclusões da sessão.

A delimitação do objetivo permite manter a investigação direcionada sem impedir a exploração de novos comportamentos relevantes.

As sessões ainda não foram executadas.

[Sessões exploratórias](docs/sessoes.md)

## Processo de investigação

A estratégia proposta considera as seguintes etapas:

1. Compreender a funcionalidade investigada.
2. Identificar o comportamento esperado.
3. Explorar diferentes condições de utilização.
4. Observar o comportamento apresentado.
5. Identificar possíveis inconsistências.
6. Formular hipóteses sobre as condições da falha.
7. Tentar reproduzir o comportamento.
8. Identificar as condições necessárias para reprodução.
9. Avaliar o impacto potencial.
10. Coletar evidências.
11. Documentar o possível defeito.
12. Avaliar a necessidade de testes de regressão.

O processo busca transformar uma observação inicial em informações que possam ser utilizadas por desenvolvedores, analistas de qualidade e demais integrantes de uma equipe de software.

## Formulação de hipóteses

Ao identificar um comportamento inesperado, é importante investigar quais condições podem estar relacionadas à ocorrência.

Exemplos de perguntas que podem direcionar a investigação:

- O comportamento acontece sempre?
- O problema depende de uma sequência específica de ações?
- A falha ocorre com diferentes dados?
- O comportamento muda após atualizar a página?
- A inconsistência ocorre em outras funcionalidades?
- Existe uma alternativa para concluir a operação?
- O problema afeta apenas a interface ou também o resultado funcional?
- O comportamento depende do navegador utilizado?
- O resultado observado está realmente em desacordo com o comportamento esperado?

Essas perguntas ajudam a delimitar a investigação e evitar conclusões precipitadas.

Uma hipótese não representa uma causa confirmada. Sua validade depende das evidências obtidas durante a exploração.

## Pontos de atenção e possíveis impactos

Durante o planejamento, foram considerados comportamentos que poderiam comprometer a qualidade da aplicação.

| Possível falha | Impacto potencial |
|---|---|
| Operação interrompida | Usuário não consegue concluir uma atividade |
| Elemento sem funcionamento | Funcionalidade indisponível ou limitada |
| Navegação incorreta | Dificuldade para continuar uma operação |
| Informação inconsistente | Decisões baseadas em dados incorretos |
| Mensagem inadequada | Dificuldade para compreender o problema |
| Problema visual | Prejuízo à experiência de utilização |
| Falha intermitente | Dificuldade de reprodução e investigação |
| Ausência de feedback | Incerteza sobre o resultado de uma ação |

Esses pontos representam possibilidades consideradas durante o planejamento, não defeitos confirmados.

Não foi elaborada uma matriz formal de riscos neste projeto.

## Cobertura dos cenários

Foram elaborados seis cenários iniciais de investigação e duas sessões exploratórias.

| Indicador | Quantidade |
|---|---:|
| Cenários de investigação documentados | 6 |
| Sessões exploratórias planejadas | 2 |
| Cenários automatizados | 0 |
| Sessões executadas | 0 |
| Defeitos confirmados | 0 |

A cobertura foi direcionada à investigação de comportamentos funcionais, inconsistências e condições de reprodução.

Os cenários representam pontos de partida para a exploração e podem ser complementados conforme novos comportamentos sejam identificados.

A documentação completa está disponível em:

[Cenários de investigação](docs/cenarios.md)

## Reprodução de defeitos

A identificação de um comportamento inesperado é apenas uma das etapas da investigação.

Para produzir um registro útil, é necessário compreender as condições em que o problema ocorre e documentar informações suficientes para permitir sua reprodução.

A investigação deve considerar:

- Ambiente utilizado;
- Navegador e versão;
- Sistema operacional;
- Funcionalidade afetada;
- Estado inicial da aplicação;
- Dados utilizados;
- Sequência de ações;
- Resultado esperado;
- Resultado observado;
- Frequência de ocorrência;
- Possibilidade de reprodução;
- Existência de alternativas;
- Evidências disponíveis.

### Frequência de ocorrência

| Classificação | Descrição |
|---|---|
| Reproduzível | O comportamento ocorre nas tentativas realizadas sob as mesmas condições |
| Intermitente | O comportamento ocorre apenas em algumas tentativas |
| Não reproduzido | O comportamento não foi observado novamente durante a investigação |

A ausência de reprodução imediata não comprova que o problema deixou de existir.

Nesses casos, devem ser registradas as condições observadas e as limitações da investigação.

## Classificação de defeitos

A classificação de defeitos considera o impacto causado pela falha e a necessidade de sua resolução.

Severidade e prioridade representam dimensões diferentes de um problema.

### Severidade

A severidade está relacionada ao impacto técnico e funcional do defeito.

| Severidade | Critério proposto |
|---|---|
| Crítica | Impede uma operação essencial, sem alternativa viável |
| Alta | Compromete significativamente uma funcionalidade importante |
| Média | Prejudica parcialmente uma funcionalidade ou possui alternativa |
| Baixa | Apresenta impacto funcional reduzido ou predominantemente visual |

### Prioridade

A prioridade está relacionada à urgência e à necessidade de resolução do problema.

| Prioridade | Critério proposto |
|---|---|
| Alta | Problema que exige atenção prioritária |
| Média | Problema relevante que pode ser tratado de forma planejada |
| Baixa | Problema que pode aguardar uma oportunidade de correção |

A prioridade pode considerar fatores como impacto no negócio, frequência de utilização, quantidade de usuários afetados e proximidade de uma entrega.

Os critérios apresentados são propostas para o contexto educacional do projeto.

Em um ambiente profissional, a classificação deve respeitar os critérios definidos pela equipe e pelo negócio.

## Diferença entre severidade e prioridade

Um defeito com baixa severidade técnica pode possuir alta prioridade de resolução.

Da mesma forma, um defeito de alta severidade pode receber uma prioridade diferente dependendo do contexto de utilização e das decisões do negócio.

Exemplos hipotéticos:

| Defeito | Severidade | Prioridade | Justificativa |
|---|---|---|---|
| Compra não pode ser finalizada | Crítica | Alta | Impede uma operação essencial |
| Informação incorreta em uma página de campanha | Baixa | Alta | Pode comprometer uma comunicação importante |
| Falha grave em uma funcionalidade desativada para os usuários | Alta | Baixa | Não apresenta exposição imediata |
| Pequeno desalinhamento visual | Baixa | Baixa | Impacto reduzido na utilização |

Os exemplos são exclusivamente ilustrativos e não representam defeitos encontrados durante a execução do projeto.

## Análise de impacto

A documentação de um defeito deve considerar não apenas o comportamento técnico, mas também suas possíveis consequências.

### Impacto no usuário

A análise pode considerar:

- Impossibilidade de concluir uma operação;
- Perda de informações;
- Necessidade de repetir ações;
- Dificuldade para compreender mensagens;
- Aumento do tempo necessário para realizar uma atividade;
- Redução da confiança na aplicação.

### Impacto no negócio

Em um sistema comercial, determinados defeitos poderiam causar:

- Perda de oportunidades de venda;
- Aumento de chamados de suporte;
- Abandono de operações;
- Retrabalho;
- Insatisfação dos clientes;
- Inconsistências operacionais;
- Comprometimento da reputação do produto.

Esses impactos são exemplos potenciais em aplicações reais e não representam prejuízos observados na plataforma AcademyBugs.

## Documentação de defeitos

Um registro de defeito deve permitir que outras pessoas compreendam o problema, reproduzam o comportamento e avaliem seu impacto.

O modelo de documentação contempla informações como:

| Campo | Finalidade |
|---|---|
| Identificador | Identificar o defeito |
| Título | Resumir o comportamento incorreto |
| Descrição | Contextualizar o problema |
| Ambiente | Informar as condições de execução |
| Pré-condições | Identificar o estado necessário |
| Passos para reprodução | Permitir a reprodução da falha |
| Resultado esperado | Descrever o comportamento previsto |
| Resultado observado | Descrever o comportamento apresentado |
| Severidade | Classificar o impacto funcional |
| Prioridade | Indicar a urgência proposta |
| Impacto | Descrever as consequências potenciais |
| Evidências | Demonstrar o comportamento observado |

A documentação deve utilizar linguagem objetiva, evitando informações subjetivas ou afirmações sobre causas que ainda não foram comprovadas.

[Modelo de registro de bugs](docs/registro-de-bugs.md)

## Exemplo ilustrativo de registro de defeito

O exemplo abaixo demonstra a estrutura proposta para documentação.

Não representa um defeito reproduzido ou confirmado neste projeto.

### BUG-EXEMPLO - Produto não é apresentado no carrinho após inclusão

**Funcionalidade:** Gerenciamento de carrinho.

**Pré-condição:** Produto disponível para seleção.

**Passos para reprodução:**

1. Acessar o catálogo de produtos.
2. Selecionar um produto.
3. Solicitar sua inclusão no carrinho.
4. Acessar o carrinho.
5. Verificar os produtos apresentados.

**Resultado esperado:**

O produto selecionado deve ser apresentado no carrinho.

**Resultado observado hipotético:**

O carrinho permanece vazio após a solicitação de inclusão.

**Severidade proposta:** Alta.

**Prioridade proposta:** Alta.

**Impacto potencial no usuário:**

Impossibilidade de continuar a jornada de compra com o produto selecionado.

**Impacto potencial no negócio:**

Possibilidade de abandono da compra em um sistema comercial.

**Evidências:** Não disponíveis. Exemplo exclusivamente didático.

**Status:** Hipotético, não confirmado.

## Coleta de evidências

As evidências são importantes para demonstrar o comportamento observado e facilitar a comunicação entre os integrantes da equipe.

Durante a execução das sessões, poderão ser utilizados:

- Capturas de tela;
- Gravações de vídeo;
- Informações do navegador;
- Registros de mensagens de erro;
- Informações do console, quando relevantes;
- Sequência de ações realizadas;
- Dados fictícios utilizados;
- Registro das condições de reprodução.

As evidências devem apresentar informações suficientes para contextualizar o problema.

Não devem conter senhas pessoais, dados sensíveis ou informações que não sejam necessárias para a investigação.

Nenhuma evidência de execução foi produzida até o momento.

## Estratégia de automação

Não foi implementada automação neste projeto.

Essa decisão foi tomada considerando que o objetivo principal está relacionado à exploração, investigação e compreensão de comportamentos inesperados.

Automatizar um cenário antes de compreender seu comportamento pode resultar em verificações pouco relevantes ou expectativas incorretas.

A estratégia proposta considera primeiro:

1. Investigar o comportamento.
2. Identificar as condições de reprodução.
3. Compreender o resultado esperado.
4. Avaliar o impacto.
5. Documentar o problema.
6. Identificar a necessidade de uma verificação automatizada.

A automação poderá ser considerada posteriormente para comportamentos estáveis, reproduzíveis e relevantes para a prevenção de regressões.

A ausência de automação é uma decisão de escopo, não uma limitação técnica obrigatória da plataforma.

## Prevenção de regressões

A investigação de defeitos pode contribuir para identificar comportamentos que precisam ser protegidos contra regressões.

Após a confirmação e eventual correção de um problema, a estratégia proposta considera:

- Reexecutar os passos que reproduziam o defeito;
- Confirmar se o comportamento esperado foi restabelecido;
- Investigar funcionalidades relacionadas;
- Avaliar possíveis impactos da correção;
- Documentar novos cenários;
- Identificar oportunidades de automação;
- Incorporar verificações relevantes à cobertura de regressão.

O objetivo é utilizar o conhecimento obtido durante a investigação para melhorar continuamente a estratégia de testes.

Nenhuma correção ou execução de regressão foi realizada neste projeto até o momento.

## Tecnologias e ferramentas

| Ferramenta ou abordagem | Finalidade |
|---|---|
| AcademyBugs | Ambiente educacional de investigação |
| Testes exploratórios | Exploração e investigação de comportamentos |
| Testes manuais | Reprodução e análise de funcionalidades |
| Session-Based Testing | Organização das sessões exploratórias |
| Browser DevTools | Apoio previsto à investigação técnica |
| Markdown | Documentação dos testes e defeitos |
| Git | Controle de versionamento |
| GitHub | Organização e disponibilização do projeto |

Ferramentas como Cypress, Selenium e Postman não foram incluídas, pois não são necessárias para o objetivo principal definido neste escopo.

## Bugs encontrados

Até o momento, não existem defeitos confirmados por execução própria.

A plataforma AcademyBugs disponibiliza exemplos de defeitos intencionais para fins educacionais.

Esses exemplos servem como referência para investigação, mas não devem ser apresentados como descobertas próprias sem reprodução e coleta de evidências.

Durante a execução, será necessário diferenciar:

- Defeitos intencionais conhecidos;
- Comportamentos inesperados observados;
- Hipóteses ainda não confirmadas;
- Problemas reproduzidos;
- Possíveis inconsistências adicionais;
- Limitações do ambiente.

Os registros deverão considerar o comportamento efetivamente observado, suas condições de reprodução e as evidências disponíveis.

## Documentação do projeto

- [Plano de testes](docs/plano-de-testes.md)
- [Cenários de investigação](docs/cenarios.md)
- [Sessões exploratórias](docs/sessoes.md)
- [Registro de bugs](docs/registro-de-bugs.md)

A documentação foi organizada para apoiar o planejamento, a execução das investigações e o registro dos resultados.

## Como executar o projeto

### Pré-requisitos

- Navegador Web;
- Conexão com a internet;
- Git, caso seja necessário clonar o repositório;
- Ferramenta para captura de evidências.

Não é necessária a instalação de frameworks de automação.

### Clonar o repositório

```bash
git clone https://github.com/Breninnn17/academybugs-qa.git
```

### Acessar o projeto

```bash
cd academybugs-qa
```

### Executar as sessões exploratórias

1. Acesse https://academybugs.com/.
2. Consulte o plano de testes.
3. Selecione uma sessão exploratória.
4. Analise o objetivo e o escopo da investigação.
5. Explore as funcionalidades relacionadas.
6. Registre comportamentos inesperados.
7. Investigue as condições de reprodução.
8. Colete evidências reais.
9. Classifique os possíveis defeitos.
10. Documente os resultados.
11. Identifique oportunidades de melhoria na cobertura.

Utilize os cenários documentados como referência inicial, sem limitar a investigação exclusivamente às hipóteses existentes.

Não utilize dados pessoais reais durante as sessões.

## Resultados e indicadores

| Indicador | Resultado |
|---|---:|
| Cenários de investigação documentados | 6 |
| Sessões exploratórias planejadas | 2 |
| Sessões exploratórias executadas | 0 |
| Cenários automatizados | 0 |
| Defeitos confirmados | 0 |
| Evidências de execução coletadas | 0 |

Os indicadores representam o planejamento e a documentação do projeto, não resultados de execução.

Ainda não existem informações sobre quantidade de defeitos reproduzidos, frequência de ocorrência ou distribuição por severidade e prioridade.

### Indicadores previstos após a execução

Após a realização das sessões, poderão ser registrados:

- Tempo dedicado à investigação;
- Funcionalidades exploradas;
- Comportamentos inesperados observados;
- Defeitos reproduzidos;
- Defeitos classificados por severidade;
- Defeitos classificados por prioridade;
- Hipóteses descartadas;
- Novos cenários identificados;
- Evidências coletadas;
- Oportunidades de automação.

Esses indicadores poderão contribuir para compreender os resultados da investigação e direcionar novas atividades de qualidade.

## Limitações do projeto

- As sessões exploratórias ainda não foram executadas.
- Os cenários representam hipóteses iniciais de investigação.
- Não existem defeitos confirmados por execução própria.
- Não existem evidências reais de execução.
- A plataforma possui defeitos intencionais.
- Não foram implementados testes automatizados.
- Não foram realizados testes de API.
- Não foram realizados testes de segurança.
- Não foram realizados testes de desempenho.
- Não existe acesso ao código-fonte para investigação da causa raiz.
- Alterações no ambiente público podem afetar a reprodução dos comportamentos.
- Os impactos de negócio apresentados são potenciais e ilustrativos.

## Status do projeto

- [x] Planejamento e estratégia de testes
- [x] Definição do escopo
- [x] Identificação de pontos de atenção
- [x] Documentação de 6 cenários de investigação
- [x] Planejamento de 2 sessões exploratórias
- [x] Definição de critérios de severidade
- [x] Definição de critérios de prioridade
- [x] Estratégia de reprodução de defeitos
- [x] Estratégia de coleta de evidências
- [x] Modelo de registro de bugs
- [x] Definição da abordagem de prevenção de regressões

## Conclusão

O projeto demonstra uma abordagem de qualidade de software direcionada à investigação, compreensão de comportamentos inesperados e documentação de possíveis defeitos.

O principal diferencial está na utilização de testes exploratórios como estratégia para identificar oportunidades de cobertura que podem não ser contempladas por roteiros previamente definidos.

A proposta considera que a atuação de um profissional de qualidade vai além da execução de testes e da utilização de ferramentas de automação.

É necessário compreender o sistema, formular hipóteses, investigar comportamentos, avaliar impactos, produzir evidências e comunicar problemas de maneira objetiva.

A investigação e o conhecimento obtido durante os testes podem contribuir para decisões mais eficientes de cobertura, automação e prevenção de regressões.

## Autor

**Breno Neves**

Analista de Qualidade de Software (QA)

GitHub: https://github.com/Breninnn17

