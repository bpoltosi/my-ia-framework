> **SUPERSEDED — 2026-12-03:** This is a historical transposition proposal, not the current module inventory or an authorization to retain/activate every listed source. The cleanup branch removed the vendored GitHub Spec Kit and BMAD Method trees. The current retained set and adaptation backlog are defined by `docs/architecture/MODULE_CATALOG.md`, `docs/architecture/INTEGRATION_MAP.md` and `docs/cleanup/REPOSITORY_CLEANUP_2026-12-03.md`. Where this plan conflicts with those documents, the cleanup record and current catalog/map take precedence. 

---

# Plano de Transposição de Módulos para o BPoltosi AI Framework

> **Tipo:** plano técnico de aquisição, cópia, adaptação e integração de módulos de projetos externos  
> **Status:** Proposta operacional — execução sujeita a validação por módulo  
> **Destino:** `bpoltosi/my-ia-framework`, branch `main`  
> **Objetivo:** incorporar integralmente os módulos externos selecionados que agreguem valor ao framework, preservando sua origem, integridade, licença, rastreabilidade e portabilidade.

---

## 1. Objetivo e regra de transposição

O BPoltosi não pretende apenas reproduzir ideias ou reescrever funcionalidades inspiradas em outros projetos. A estratégia aprovada para esta etapa de trabalho é **copiar integralmente os módulos selecionados que forem úteis**, incluindo os arquivos necessários para que cada módulo continue funcional, e então integrá-los à arquitetura própria.

A transposição deve seguir quatro regras:

1. **Cópia integral antes de adaptação:** copiar o módulo completo e suas dependências internas identificadas, sem selecionar trechos arbitrários de sua implementação.
2. **Origem preservada:** manter repositório de origem, versão/commit, licença, avisos de copyright e estrutura original identificáveis.
3. **Integração desacoplada:** conectar o módulo ao BPoltosi por adaptadores, configurações e contratos próprios sempre que possível; evitar alterações internas desnecessárias.
4. **Validação antes de adoção:** uma cópia não significa que o módulo foi integrado, está seguro, é compatível ou está aprovado para uso.

O resultado desejado é um framework composto por módulos reutilizados e módulos próprios, com fronteiras explícitas e possibilidade de atualizar ou substituir cada componente.

## 2. Escopo e seleção de fontes

A seleção deriva da análise comparativa anterior. A inclusão abaixo representa **prioridade de investigação e transposição**, não uma afirmação de que todos os componentes já foram testados no ambiente do BPoltosi.

### 2.1 Fontes prioritárias

| Fonte | Repositório | Módulos/partes a investigar e copiar integralmente | Responsabilidade pretendida no BPoltosi |
|---|---|---|---|
| GitHub Spec Kit | https://github.com/github/spec-kit | Extensions; Integrations; Presets; Workflows; Workflow Steps; Bundles; componentes de catálogo necessários à distribuição | Sistema extensível de processos, presets, templates, workflows e adaptadores de agentes |
| OpenSpec | https://github.com/Fission-AI/OpenSpec | Core skills/workflows; schemas; templates; mecanismo de changes/specs/archive; validação e configuração associadas | Fonte canônica de especificações, mudanças, schemas e ciclo de vida de mudanças |
| Spec Kitty | https://github.com/spec-kitty/spec-kitty | Mission/work-package model; execução e estados; execution lanes; integração Git/worktrees; revisão, aceitação e consolidação; scripts e testes associados | Execução governada, paralelismo, isolamento de workspaces Git e rastreamento de tarefas |
| BMAD Method | https://github.com/bmad-code-org/BMAD-METHOD | Agentes/personas; skills; workflows; módulos; Builder/Toolsmith e componentes de instalação necessários | Biblioteca de agentes especializados, skills, workflows e mecanismo de criação de módulos |
| Superpowers | https://github.com/obra/superpowers | Skills completas de engenharia de software, especialmente brainstorming, planning, TDD, debugging, verification e code review; dependências e referências de cada skill | Biblioteca de práticas operacionais de engenharia para Developer e Reviewer |
| SpecWeave | https://github.com/anton-abyzov/specweave | Módulos de evidências, rastreabilidade, handoffs, validação e documentação de execução que sejam independentes e reutilizáveis | Camada de evidências e rastreabilidade do ciclo de entrega |

**Nota:** nomes acima são áreas funcionais a investigar, não garantias de nomes de diretórios ou de APIs estáveis. Antes de copiar, localizar no commit selecionado o caminho real, os arquivos de entrada, dependências, testes, licença e instruções de instalação. Não criar caminhos presumidos nem reconstruir módulos incompletos a partir de exemplos da documentação.

### 2.2 Ordem de prioridade

1. **OpenSpec:** estabelecer o formato canônico de especificação e gerenciamento de mudanças.
2. **Spec Kit:** transpor os mecanismos extensíveis de presets, extensões e workflows.
3. **Spec Kitty:** transpor o modelo de execução, work packages, lanes e integração Git.
4. **BMAD:** transpor agentes, skills, workflows e mecanismo de composição.
5. **Superpowers:** incorporar práticas de engenharia como skills completas.
6. **SpecWeave:** incorporar os mecanismos úteis de evidência, handoff e rastreabilidade.

A ordem poderá ser alterada se a inspeção de dependências mostrar que um módulo depende de outro ou se uma incompatibilidade impedir sua adoção.

## 3. Princípios de arquitetura para a composição

### 3.1 Uma autoridade por responsabilidade

Para evitar sistemas concorrentes, adotar inicialmente esta divisão:

| Responsabilidade | Fonte principal | Regra |
|---|---|---|
| Especificações vigentes e mudanças propostas | OpenSpec | Um único modelo canônico de Specs/Changes/Archive |
| Extensibilidade e composição de processos | Spec Kit | Reutilizar componentes selecionados; não criar uma segunda fonte de verdade para Specs |
| Execução de work packages e worktrees | Spec Kitty | Integrar ao fluxo próprio; não delegar autoridade de governança |
| Personas, agentes e composição de skills | BMAD | Adaptar aos cinco papéis oficiais do BPoltosi |
| Práticas de engenharia | Superpowers | Skills podem ser chamadas por diferentes agentes |
| Evidências e handoffs | SpecWeave | Um contrato único de evidências no BPoltosi |

Essa divisão é uma proposta de integração. Não se deve executar dois motores concorrentes para controlar o mesmo estado de uma tarefa.

### 3.2 Cinco agentes permanecem como arquitetura principal

Os módulos transpostos devem respeitar os cinco papéis já definidos:

- **Orchestrator:** seleciona agentes, skills e workflows; coordena, delega e acompanha.
- **Planner:** mantém visão ampla do projeto e define a abordagem.
- **Task Designer:** transforma planos em especificações, tarefas, dependências, critérios de aceitação e pacotes de contexto.
- **Developer:** implementa dentro do escopo autorizado e apresenta evidências.
- **Reviewer:** valida independentemente requisitos, critérios, implementação, testes, segurança e escopo.

Personas adicionais encontradas no BMAD não devem ser adicionadas automaticamente como agentes de primeiro nível. Devem ser transpostas como especializações, skills, perfis ou subagentes subordinados a um dos cinco papéis, salvo decisão humana posterior.

### 3.3 Separação Git e Obsidian

- **Git:** módulos reutilizáveis, agentes, skills, workflows, schemas, templates, políticas, scripts, adaptadores, testes e documentação operacional do framework.
- **Obsidian:** contexto, requisitos, decisões, pesquisas, planejamento e memória específicos de cada projeto.

Não copiar conhecimento específico de projetos externos para a base reutilizável. Não assumir que a transposição resolve o mecanismo de consulta e atualização do Obsidian.

### 3.4 Gateway e execução

- Todos os agentes devem continuar acessando modelos exclusivamente por **LiteLLM**.
- A topologia pretendida permanece **Agentes/OpenCode → LiteLLM → 9Router → provedores/modelos**.
- Nenhum módulo externo pode introduzir acesso direto a provedores que contorne o LiteLLM.
- Git worktrees não equivalem a sandbox de segurança. A execução isolada continua sendo responsabilidade da camada de ambiente/AI Jail e controles associados.
- Docker Compose gerencia serviços de infraestrutura, não a interface gráfica do Orca.

## 4. Estrutura de destino proposta

A estrutura abaixo é uma organização-alvo. Deve ser conciliada com a estrutura real do repositório antes de criar diretórios ou mover arquivos.

```text
my-ia-framework/
├── PROJECT_CONTEXT.md
├── README.md
├── docs/
│   ├── architecture/
│   │   ├── TRANSPOSTION_PLAN.md
│   │   ├── MODULE_CATALOG.md
│   │   ├── INTEGRATION_MAP.md
│   │   └── DECISIONS/
│   ├── operations/
│   └── adoption/
├── third_party/
│   ├── spec-kit/
│   │   ├── UPSTREAM.md
│   │   └── <cópia integral do módulo selecionado>
│   ├── openspec/
│   │   ├── UPSTREAM.md
│   │   └── <cópia integral do módulo selecionado>
│   ├── spec-kitty/
│   │   ├── UPSTREAM.md
│   │   └── <cópia integral do módulo selecionado>
│   ├── bmad-method/
│   │   ├── UPSTREAM.md
│   │   └── <cópia integral do módulo selecionado>
│   ├── superpowers/
│   │   ├── UPSTREAM.md
│   │   └── <cópia integral do módulo selecionado>
│   └── specweave/
│       ├── UPSTREAM.md
│       └── <cópia integral do módulo selecionado>
├── framework/
│   ├── agents/
│   ├── skills/
│   ├── workflows/
│   ├── schemas/
│   ├── templates/
│   ├── policies/
│   ├── adapters/
│   └── contracts/
├── integrations/
│   ├── opencode/
│   ├── litellm/
│   ├── 9router/
│   ├── git/
│   └── project-context/
├── scripts/
└── tests/
    ├── unit/
    ├── integration/
    ├── compatibility/
    └── security/
```

### Regras de organização

1. `third_party/<projeto>/` guarda a cópia upstream, preservando a estrutura interna do módulo selecionado.
2. Não renomear ou reorganizar arquivos internos da cópia sem registrar a alteração.
3. `UPSTREAM.md` registra origem, versão, commit, caminho original, licença, data da cópia e alterações locais.
4. `framework/` contém contratos, adaptadores e código próprio do BPoltosi.
5. Skills externas podem ser disponibilizadas ao OpenCode por links, cópias de distribuição ou adaptadores, conforme compatibilidade validada. A cópia canônica deve continuar rastreável.
6. Não manter duas cópias editáveis e divergentes da mesma skill.
7. Não misturar arquivos de fontes diferentes no mesmo módulo sem registrar cada origem.

O nome do documento pode ser ajustado à convenção final do repositório; o caminho sugerido para este plano é `docs/architecture/TRANSPOSITION_PLAN.md`.

## 5. Processo obrigatório por módulo

Nenhum módulo deve ser copiado diretamente para a estrutura ativa sem passar pelas etapas seguintes.

### Etapa A — Identificação upstream

Registrar:

- Nome do projeto e URL oficial.
- Branch/tag de origem.
- Commit SHA exato.
- Data da inspeção.
- Caminho original do módulo.
- Arquivos incluídos e excluídos.
- Linguagem, runtime e gerenciador de pacotes.
- Dependências externas e internas.
- Comandos de instalação, execução e teste.
- Licença e avisos de copyright.
- Compatibilidade declarada e limitações conhecidas.

Usar tag ou commit imutável; não basear uma cópia reproduzível apenas em `main` ou `latest`.

### Etapa B — Delimitação do módulo completo

Identificar o menor conjunto que ainda constitui um módulo funcional e completo:

- Arquivo de entrada ou manifesto.
- Implementação integral.
- Templates, prompts e schemas referenciados.
- Configurações padrão.
- Scripts chamados pelo módulo.
- Bibliotecas locais e dependências internas.
- Testes e fixtures.
- Documentação operacional necessária.
- Licenças e avisos exigidos.

Usar busca de referências/imports e executar os testes upstream quando possível. Não considerar uma pasta isolada completa se ela depende de arquivos externos à pasta.

Produzir um manifesto de conteúdo com caminho original, tamanho e hash SHA-256 de cada arquivo copiado. O manifesto permitirá verificar se a cópia corresponde ao upstream.

### Etapa C — Revisão jurídica e de segurança

Antes da cópia:

1. Ler o arquivo de licença do repositório e quaisquer licenças específicas de subpastas.
2. Verificar copyright, NOTICE, atribuições e condições de redistribuição.
3. Registrar licenças de dependências incorporadas.
4. Verificar se o módulo contém segredos, tokens, dados pessoais, URLs privadas ou credenciais de exemplo não sanitizadas.
5. Inspecionar scripts de instalação, hooks, comandos shell, execução dinâmica, acesso à rede, escrita fora do workspace e coleta de telemetria.
6. Verificar dependências abandonadas, vulnerabilidades conhecidas e origem dos pacotes.
7. Registrar riscos e medidas de contenção.

Não presumir que todos os arquivos de um repositório possuem a mesma licença. Não remover cabeçalhos de copyright. Se a licença ou a titularidade não permitir a redistribuição pretendida, não copiar o módulo até resolver a questão; considerar dependência externa, integração sem cópia ou substituição.

### Etapa D — Cópia integral e preservação

1. Copiar o módulo completo a partir do commit registrado.
2. Preservar a hierarquia e os nomes originais dos arquivos.
3. Preservar LICENSE, NOTICE, copyright e documentação de atribuição aplicáveis.
4. Não fazer refatoração, tradução, renomeação ou alteração funcional durante a cópia inicial.
5. Criar `UPSTREAM.md` e o manifesto de hashes.
6. Comparar hashes entre origem e destino.
7. Registrar explicitamente arquivos omitidos e justificativas.

A cópia inicial deve ser uma fotografia fiel do módulo selecionado. Adaptações serão feitas em etapa separada.

### Etapa E — Execução isolada do upstream

Antes de integrar ao BPoltosi:

- Instalar em ambiente descartável.
- Seguir a instalação oficial da versão fixada.
- Executar testes upstream.
- Executar um exemplo mínimo.
- Registrar comandos, versões, logs e resultados.
- Verificar comportamento sem credenciais reais.
- Confirmar que o módulo não exige acesso direto ao provedor de IA.
- Registrar falhas e diferenças entre Windows 10, PowerShell, WSL2 e Linux quando aplicável.

Não declarar compatibilidade Windows apenas porque o projeto é baseado em Python, Node.js ou Markdown.

### Etapa F — Adaptador BPoltosi

Implementar a integração fora da cópia upstream sempre que possível.

O adaptador deve:

- Mapear os comandos e eventos externos para contratos próprios.
- Traduzir entradas e saídas.
- Aplicar permissões e políticas BPoltosi.
- Direcionar chamadas de modelos ao LiteLLM.
- Registrar estado e evidências no formato comum.
- Respeitar os cinco papéis de agentes.
- Tratar erros, timeout, cancelamento e retomada.
- Evitar dependência de caminhos locais fixos.
- Não permitir que módulos externos alterem a Constituição ou políticas fundamentais sem aprovação humana.

Se uma alteração interna for inevitável, documentar patch, motivo, impacto, testes e procedimento para reaplicar a alteração sobre uma versão upstream futura.

### Etapa G — Testes de integração e aceitação

Executar os testes definidos na seção 10. A integração só pode ser marcada como validada depois de evidências reproduzíveis.

### Etapa H — Registro e manutenção

Registrar:

- Versão upstream adotada.
- Commit de origem.
- Commit de incorporação no BPoltosi.
- Hashes.
- Patches locais.
- Testes executados.
- Compatibilidades verificadas.
- Limitações conhecidas.
- Responsável pela manutenção.
- Política e periodicidade de atualização.

## 6. Plano de transposição por projeto

### 6.1 GitHub Spec Kit

**Objetivo:** reutilizar a arquitetura de extensibilidade e execução de processos.

**Módulos a inspecionar e transpor:**

1. **Integrations:** adaptadores para agentes; identificar arquivos de instalação, comandos, plugins, hooks e templates específicos de cada agente. Priorizar a integração OpenCode.
2. **Extensions:** estrutura completa de extensão, manifesto, instalação, dependências, pontos de extensão e exemplos oficiais.
3. **Presets:** resolução hierárquica, templates, configuração e overrides locais.
4. **Workflows:** parser, esquema YAML, executor, controle de fluxo, variáveis, outputs, tratamento de erro e estado.
5. **Workflow Steps:** implementação e contratos de cada tipo de etapa, incluindo chamadas de agentes/comandos, condicionais, loops, paralelismo, gates e checkpoints, se presentes na versão fixada.
6. **Bundles/Catalogs:** empacotamento, descoberta, instalação e distribuição dos componentes selecionados.

**Integração pretendida:**

- Usar presets para perfis de projeto e políticas de templates.
- Usar workflows para processos compostos e reproduzíveis.
- Usar steps como unidades reutilizáveis.
- Usar integrations para desacoplar o processo do agente.
- Manter OpenSpec como fonte canônica de Specs/Changes; não duplicar o modelo de especificação do Spec Kit sem necessidade comprovada.

**Adaptações obrigatórias:**

- Remover ou bloquear qualquer caminho de chamada de modelo que não passe pelo LiteLLM.
- Fazer gates de aprovação respeitarem a política humana do BPoltosi.
- Persistir estado sem registrar segredos.
- Separar paralelismo lógico de isolamento real de execução.
- Validar retomada após falha e comportamento idempotente.

**Critério específico de aceite:** um workflow BPoltosi deve poder executar etapas sequenciais e condicionais, registrar estado, pausar para aprovação e retomar sem perder o histórico; o agente subjacente deve ser substituível por adaptador.

### 6.2 OpenSpec

**Objetivo:** adotar o núcleo de especificações, mudanças e schemas.

**Módulos a inspecionar e transpor:**

1. Skills e instruções completas de exploração, proposta, aplicação, atualização, sincronização e arquivamento.
2. CLI e comandos necessários para inicializar, validar e operar o ciclo de mudanças.
3. Estrutura de `specs/`, `changes/` e `archive/`.
4. Schemas oficiais e mecanismo de schemas customizados.
5. Templates e regras de dependência entre artefatos.
6. Configuração do projeto e mecanismo de descoberta de skills.
7. Testes de validação, parsing e ciclo de vida.

**Integração pretendida:**

- Usar `specs/` como especificação vigente.
- Usar `changes/` para propostas e alterações em andamento.
- Usar `archive/` para histórico de mudanças concluídas.
- Criar schemas BPoltosi para feature, bugfix, refactor, migração e mudança arquitetural.
- Mapear os artefatos para Planner e Task Designer.
- Fazer o Reviewer verificar critérios e evidências antes de aceitar a mudança.

**Regra de autoridade:** OpenSpec organiza artefatos e fluxo de mudança; não aprova mudanças de política ou arquitetura fundamental do próprio BPoltosi.

**Critério específico de aceite:** criar uma mudança, validar dependências e artefatos, aplicar a mudança, atualizar a especificação vigente e arquivar o registro sem duplicar a fonte de verdade.

### 6.3 Spec Kitty

**Objetivo:** reutilizar o modelo de execução governada e paralelismo baseado em Git.

**Módulos a inspecionar e transpor:**

1. Mission e Work Package: modelo de dados, arquivos, estados, IDs, dependências e critérios de conclusão.
2. Planejamento de execução: decomposição, dependências, seleção de tarefas executáveis e ordenação.
3. Execution Lanes: atribuição de tarefas a lanes, ownership, superfícies de alteração e regras de concorrência.
4. Git Worktrees: criação, associação de branch, atualização, limpeza e recuperação.
5. Review/Accept/Merge: transições de estado, validações, aprovação e consolidação.
6. CLI, scripts, templates, documentação e testes que implementam os recursos anteriores.

**Integração pretendida:**

- Task Designer cria work packages com escopo, critérios, dependências e contexto mínimo.
- Orchestrator distribui e acompanha a execução.
- Developer trabalha apenas no workspace autorizado.
- Reviewer verifica o resultado independentemente.
- A consolidação ocorre após aprovação e verificações exigidas.

**Adaptações obrigatórias:**

- Não confundir worktree com sandbox.
- Não permitir merge ou alteração destrutiva sem autorização correspondente.
- Tratar colisões de arquivos e dependências compartilhadas.
- Definir limpeza segura de worktrees abandonados.
- Garantir que credenciais e arquivos sensíveis não sejam copiados para worktrees indevidos.
- Testar operações Git em Windows/WSL2 e no ambiente efetivo do AI Jail.

**Versão:** avaliar separadamente a linha estável e versões pré-release. Não incorporar release candidate como base de produção sem aprovação explícita e testes de compatibilidade.

**Critério específico de aceite:** duas tarefas independentes devem executar em worktrees distintos, manter estado rastreável, passar por revisão e ser consolidadas sem perda de alterações ou cruzamento de contexto.

### 6.4 BMAD Method

**Objetivo:** reutilizar a composição de personas, agentes, skills e workflows.

**Módulos a inspecionar e transpor:**

1. Definições completas de agentes/personas e seus contratos.
2. Skills completas e seus arquivos de referência.
3. Workflows e tarefas associados.
4. Mecanismo de módulos e configuração.
5. Builder/Toolsmith e templates para criar componentes.
6. Instalador e adaptadores de distribuição necessários.
7. Testes e documentação de validação.

**Integração pretendida:**

- Mapear personas para os cinco agentes BPoltosi.
- Transformar especializações adicionais em skills ou perfis.
- Reutilizar workflows sem conceder autoridade extra ao agente.
- Aproveitar o Builder para criar e revisar componentes próprios.
- Manter instruções portáveis e evitar dependência de um único agente.

**Adaptações obrigatórias:**

- Unificar descoberta e distribuição de skills.
- Evitar duplicação de skills em diferentes diretórios.
- Remover instruções que conflitem com a Constituição BPoltosi.
- Restringir scripts e comandos por política.
- Garantir que agentes não aprovem alterações às próprias regras.
- Validar compatibilidade real com OpenCode; skill carregável não significa automaticamente agente nativo ou delegação funcional.

**Critério específico de aceite:** cada um dos cinco agentes deve conseguir descobrir e executar skills autorizadas sem carregar personas concorrentes, duplicar instruções ou contornar permissões.

### 6.5 Superpowers

**Objetivo:** incorporar práticas completas de engenharia como skills reutilizáveis.

**Prioridades de investigação:**

- Brainstorming e esclarecimento de requisitos.
- Writing/implementation plans.
- Test-Driven Development.
- Debugging sistemático.
- Verification antes de declarar conclusão.
- Code review.
- Finalização de branches e integração.
- Gestão de subagentes, se aplicável à versão escolhida.

Copiar cada skill completa, incluindo arquivos auxiliares e referências chamadas por ela. Não copiar apenas o `SKILL.md` se o conteúdo depender de outros arquivos.

**Mapeamento inicial:**

| Capacidade | Agente consumidor |
|---|---|
| Brainstorming e esclarecimento | Planner / Task Designer |
| Planejamento de implementação | Planner / Task Designer |
| TDD | Developer |
| Debugging | Developer |
| Verification | Developer e Reviewer, com responsabilidades distintas |
| Code review | Reviewer |
| Finalização de branch | Developer / Orchestrator, conforme permissão |

**Regra:** skills não substituem a especificação, os testes automatizados, a revisão independente nem as políticas de segurança.

### 6.6 SpecWeave

**Objetivo:** selecionar mecanismos reutilizáveis de evidência e rastreabilidade.

**Prioridades de investigação:**

- Modelo de requisitos ligados a tarefas e implementação.
- Evidências de execução e validação.
- Handoffs entre etapas e agentes.
- Registro de decisões e resultados.
- Relatórios de verificação.
- Templates e integrações que sejam independentes de serviços proprietários.

**Integração pretendida:**

Definir um contrato único de evidência BPoltosi que possa referenciar:

- ID da solicitação.
- ID da especificação/mudança.
- ID do work package.
- Agente executor e agente revisor.
- Arquivos e commits afetados.
- Comandos de teste executados.
- Resultado, logs e artefatos.
- Critérios aprovados/reprovados.
- Pendências e riscos.
- Aprovação humana, quando exigida.

Não adotar um segundo sistema de requisitos se ele duplicar o OpenSpec. Transpor somente o mecanismo de evidências/handoff que puder ser integrado sem conflito.

## 7. Contratos comuns obrigatórios

Antes de conectar os módulos, definir contratos mínimos independentes de ferramenta.

### 7.1 Contrato de tarefa

Campos mínimos:

- `task_id`
- `change_id`
- `title`
- `objective`
- `scope_in`
- `scope_out`
- `acceptance_criteria`
- `dependencies`
- `required_context`
- `assigned_role`
- `workspace_id`
- `status`
- `created_at`
- `updated_at`

### 7.2 Contrato de execução

Campos mínimos:

- `run_id`
- `task_id`
- `agent_role`
- `model_route`
- `workspace`
- `started_at`
- `finished_at`
- `status`
- `attempt`
- `input_artifact_refs`
- `output_artifact_refs`
- `error`

Não registrar API keys, tokens ou segredos nos campos de estado ou logs.

### 7.3 Contrato de revisão

Campos mínimos:

- `review_id`
- `task_id`
- `reviewer_role`
- `independence_note`
- `criteria_results`
- `findings`
- `severity`
- `decision`
- `evidence_refs`
- `reviewed_at`

Decisões possíveis: `approved`, `changes_requested`, `blocked`. A aprovação deve estar vinculada a critérios e evidências.

### 7.4 Contrato de evidência

Toda evidência deve registrar origem, timestamp, comando ou processo que a produziu, resultado, referência ao artefato e integridade quando aplicável. Uma declaração textual do agente não é evidência suficiente de que um teste foi executado.

## 8. Compatibilidade e adaptadores

A portabilidade deve ser implementada por adaptadores, não por cópias divergentes dos módulos.

### 8.1 OpenCode

Validar para cada módulo:

- Localização e convenção de skills.
- Descoberta de comandos.
- Formato de agentes e subagentes.
- Hooks/plugins.
- Argumentos e contexto de invocação.
- Permissões e execução de shell.
- Comportamento em Orca + OpenCode.

Não assumir que caminhos de comandos com singular/plural ou convenções de versões diferentes sejam equivalentes. Verificar a documentação e o comportamento da versão instalada.

### 8.2 Sistemas operacionais

Testar no mínimo:

- Windows 10 + PowerShell.
- WSL2 + distribuição Linux escolhida.
- Docker/ambiente de execução utilizado.
- AI Jail, quando integrado.

Registrar caminhos, permissões, symlinks, line endings, processos filhos, sinais de interrupção e comportamento do Git Worktree.

### 8.3 Modelos

Todos os adaptadores devem encaminhar chamadas de modelo ao LiteLLM. A seleção de modelos/Combos por função será configurada centralmente, sem credenciais de provedores nos módulos transpostos.

## 9. Controle de versões e atualizações upstream

Cada módulo transposto deve ter um registro independente.

Exemplo de `UPSTREAM.md`:

```yaml
module: <module-name>
upstream:
  repository: <https-url>
  ref: <tag-or-branch>
  commit: <full-commit-sha>
  original_path: <path-in-upstream>
  copied_at: <YYYY-MM-DD>
license:
  identifier: <SPDX-or-unknown>
  files:
    - LICENSE
    - NOTICE
local_changes:
  - id: <patch-id>
    description: <reason>
    files:
      - <path>
validation:
  upstream_tests: <passed|failed|not-run>
  integration_tests: <passed|failed|not-run>
  platforms:
    - <tested-platform>
status: <inspected|copied|validated|integrated|deprecated>
```

### Política de atualização

1. Não atualizar automaticamente para `main` ou `latest`.
2. Monitorar releases e mudanças relevantes upstream.
3. Comparar commit atual e novo commit.
4. Revisar breaking changes, licença e dependências.
5. Reaplicar patches locais de forma explícita.
6. Executar testes upstream e BPoltosi.
7. Submeter a atualização à revisão.
8. Registrar a versão adotada e o motivo.

Quando possível, manter um patch set pequeno e isolado. Se a adaptação local crescer a ponto de dificultar atualizações, reavaliar a fronteira do adaptador ou manter um fork identificado.

## 10. Matriz mínima de testes e aceite

Cada módulo deve passar pelos testes aplicáveis abaixo:

| ID | Teste | Critério de aceite |
|---|---|---|
| TP-01 | Integridade da cópia | Hashes conferem com o commit upstream para arquivos não modificados |
| TP-02 | Licença e atribuição | Licenças, copyright e NOTICE preservados e revisados |
| TP-03 | Instalação isolada | Instalação reproduzível a partir da versão fixada |
| TP-04 | Testes upstream | Suíte upstream executada; falhas registradas |
| TP-05 | Inicialização | Módulo inicia com configuração documentada |
| TP-06 | OpenCode | Descoberta e invocação verificadas na versão-alvo |
| TP-07 | LiteLLM | Chamadas de modelo passam pelo gateway obrigatório |
| TP-08 | Permissões | Ações não autorizadas são bloqueadas |
| TP-09 | Estado | Interrupção e retomada não corrompem o estado |
| TP-10 | Evidências | Resultados possuem referências verificáveis |
| TP-11 | Windows/WSL2 | Plataformas pretendidas testadas ou limitações declaradas |
| TP-12 | Git/worktrees | Concorrência, limpeza e recuperação testadas quando aplicável |
| TP-13 | Segurança | Scripts, dependências, rede e escrita revisados |
| TP-14 | Portabilidade | Artefatos essenciais podem ser consumidos sem dependência oculta do runtime original |
| TP-15 | Regressão | Integração não quebra os cinco agentes nem os contratos comuns |

Estados de adoção:

- `identified`: módulo localizado.
- `inspected`: código, dependências e licença revisados.
- `approved_for_copy`: revisão autoriza a cópia.
- `copied`: cópia integral e hashes conferidos.
- `upstream_validated`: testes originais executados.
- `adapted`: adaptador BPoltosi implementado.
- `integrated`: integrado ao fluxo do framework.
- `validated`: testes de aceite aprovados.
- `rejected` ou `deprecated`: não adotado ou removido do uso ativo.

Não usar o estado `integrated` como sinônimo de `validated`.

## 11. Sequência de execução do programa

### Fase 0 — Preparação

- Confirmar estrutura do repositório e convenções.
- Criar catálogo de módulos.
- Definir contratos comuns.
- Definir política de licenças e segurança.
- Preparar ambiente isolado de inspeção.
- Definir formato de manifesto e evidências.

**Saída:** catálogo e critérios aprovados.

### Fase 1 — OpenSpec

- Fixar versão e commit.
- Delimitar módulo completo.
- Revisar licença e dependências.
- Copiar e validar.
- Criar schemas BPoltosi.
- Validar ciclo completo de mudança.

**Saída:** especificação e change management operacionais.

### Fase 2 — Spec Kit

- Fixar versão e commit.
- Inspecionar extensões, presets e motor de workflows.
- Copiar módulos completos e dependências.
- Validar integração OpenCode.
- Integrar workflows sem duplicar a autoridade do OpenSpec.

**Saída:** infraestrutura extensível de processos.

### Fase 3 — Spec Kitty

- Selecionar versão estável ou justificar pré-release.
- Copiar modelo de work packages e execução.
- Validar worktrees e lanes.
- Testar concorrência, interrupção e consolidação.
- Integrar gates humanos e AI Jail.

**Saída:** execução paralela rastreável.

### Fase 4 — BMAD

- Copiar agentes, skills, workflows e Builder selecionados.
- Mapear personas aos cinco agentes.
- Eliminar duplicações e conflitos.
- Validar descoberta e invocação no OpenCode.

**Saída:** biblioteca de agentes e capacidades alinhada à arquitetura BPoltosi.

### Fase 5 — Superpowers e SpecWeave

- Copiar skills completas e módulos de evidência selecionados.
- Integrar ao catálogo único de skills.
- Integrar evidências ao contrato comum.
- Validar handoffs e revisão independente.

**Saída:** práticas de engenharia e evidências integradas.

### Fase 6 — Integração sistêmica

- Integrar todos os adaptadores.
- Validar fluxo Planner → Task Designer → Developer → Reviewer.
- Validar coordenação pelo Orchestrator.
- Testar LiteLLM → 9Router.
- Testar Windows/WSL2/Docker/AI Jail.
- Executar missão de ponta a ponta.
- Documentar limitações e decisões pendentes.

**Saída:** versão integrada candidata à adoção.

## 12. Regras de segurança e governança

1. Módulos externos são código/instruções de terceiros e devem ser tratados como não confiáveis até revisão.
2. Não executar scripts de instalação ou hooks em ambiente principal antes da inspeção.
3. Não fornecer segredos, arquivos pessoais ou acesso irrestrito ao workspace durante testes.
4. Restringir rede, filesystem, subprocessos e permissões ao mínimo necessário.
5. Não permitir que módulos transpostos alterem políticas, permissões ou instruções fundamentais sem aprovação humana.
6. Não permitir que o Developer seja o único responsável por validar a própria implementação.
7. O Reviewer deve receber os requisitos originais e evidências, não apenas o resumo do Developer.
8. Mudanças no framework devem passar por revisão e aprovação humana.
9. Atualizações upstream devem ser tratadas como mudanças de dependência e submetidas aos mesmos controles.
10. Um módulo rejeitado deve permanecer fora do caminho de execução ativo; não deixar cópias parcialmente instaladas disponíveis para descoberta automática.

## 13. Entregáveis obrigatórios por módulo

Cada transposição deve produzir:

- Cópia integral do módulo selecionado.
- Arquivos de licença, copyright e atribuição aplicáveis.
- `UPSTREAM.md` com commit e caminho de origem.
- Manifesto de arquivos e hashes.
- Inventário de dependências.
- Relatório de inspeção de segurança.
- Resultado dos testes upstream.
- Adaptador BPoltosi, quando necessário.
- Testes de integração.
- Registro de compatibilidade.
- Limitações conhecidas.
- Decisão de adoção e responsável pela manutenção.

## 14. Condições para considerar o programa concluído

O programa de transposição será considerado concluído quando:

1. Todos os módulos selecionados tiverem estado final registrado.
2. Cópias aprovadas forem reproduzíveis a partir de commits upstream fixados.
3. Licenças e atribuições estiverem preservadas.
4. Nenhuma funcionalidade duplicar a autoridade de outra camada sem justificativa.
5. Os cinco agentes utilizarem os módulos por contratos e permissões definidos.
6. Todas as chamadas de modelos respeitarem LiteLLM.
7. Work packages, mudanças, execuções, revisões e evidências forem rastreáveis.
8. O fluxo de aprovação humana estiver preservado.
9. A integração com OpenCode e o ambiente Windows/WSL2 estiver testada ou tiver limitações documentadas.
10. Houver uma missão ponta a ponta aprovada com evidências reproduzíveis.

---

## 15. Decisões ainda necessárias

Os itens abaixo permanecem em aberto e não devem ser tratados como decisões já aprovadas:

- Versões/commits exatos de cada fonte.
- Licenças e escopo de redistribuição de cada módulo e dependência.
- Lista final de módulos a copiar após inspeção de código.
- Estratégia de manter cópias upstream, forks ou dependências externas.
- Contrato definitivo de estado e persistência.
- Motor de workflow principal.
- Relação entre OpenSpec e workflows do Spec Kit.
- Relação entre Spec Kitty e AI Jail.
- Estratégia de distribuição de skills no OpenCode.
- Política de atualização e manutenção upstream.
- Localização e organização finais de cada módulo no repositório.

**Regra final:** copiar integralmente os módulos selecionados, preservar sua procedência e integridade, e adaptar por camadas. Não transformar a cópia em uma reescrita silenciosa, não ocultar divergências upstream e não incorporar código sem revisão de licença, segurança e compatibilidade.
