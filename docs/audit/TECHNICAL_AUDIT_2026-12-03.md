# Auditoria técnica — BPoltosi AI Framework

- Data: 2026-12-03
- Repositório: `bpoltosi/my-ia-framework`
- Branch de auditoria: `audit/technical-audit-2026-12-03`
- Branch-base: `main`
- Commit-base: `92c441e1436ce6408377ca3d3f62ca18280b62fa`
- Natureza: auditoria estática inicial; não representa certificação de segurança.

## 1. Escopo e método

Foi inventariada a árvore Git completa da branch `main`: 8.388 arquivos, dos quais 5 estão fora de `third_party/` e 8.383 estão nas seis cópias upstream. Foram lidos os documentos próprios de contexto e arquitetura, o catálogo de módulos, o plano de transposição e os seis registros `UPSTREAM.md`. Também foram inspecionados diretamente pontos de entrada relevantes para execução de comandos, operações Git remotas, telemetria, atualização e plugin OpenCode.

A leitura dirigida não equivale a revisão linha a linha de todos os 8.383 arquivos. Os resultados de varreduras e integridade descritos nos registros upstream foram tratados como evidência declarada pelo processo anterior, não como verificações reproduzidas nesta auditoria.

## 2. Inventário e maturidade

| Indicador | Resultado |
|---|---:|
| Arquivos na árvore | 8.388 |
| Arquivos próprios fora de `third_party/` | 5 |
| Arquivos em `third_party/` | 8.383 |
| Módulos upstream | 6 |
| Workflows próprios em `.github/workflows/` | 0 |
| Diretórios próprios de runtime, adapters, policies e tests | Não encontrados |

Os únicos arquivos próprios são `README.md`, `PROJECT_CONTEXT.md` e três documentos em `docs/architecture/`. Os módulos copiados são OpenSpec, GitHub Spec Kit, Spec Kitty, BMAD Method, Superpowers e SpecWeave.

O catálogo e o mapa de integração classificam os seis módulos como `copied`, não como `adapted`, `integrated` ou `validated`. Essa classificação é correta e deve ser preservada até que haja evidências reproduzíveis.

## 3. Achados

### A-01 — Execução de shell sem enforcement de allowlist no adaptador [CRITICAL]

Arquivo: `third_party/specweave/src/core/tasks/run-shell.ts`

O executor utiliza `spawn(cmd, { cwd, shell: true, env: process.env, ... })`. O limite de tempo e de saída reduz alguns riscos operacionais, mas não restringe quais comandos podem ser executados, quais variáveis de ambiente são herdadas nem o alcance do processo no host.

**Impacto:** execução arbitrária de comandos de configuração/tarefas no contexto de permissões do processo que hospeda o agente.

**Adaptação requerida:** não ativar no host. Criar adaptador BPoltosi com allowlist de executáveis e argumentos, ambiente reduzido, diretório de trabalho validado, limites de recursos e execução dentro de sandbox aprovada. Registrar comando, identidade, exit code e evidências. Testes devem cobrir metacaracteres, path traversal, variáveis herdadas, timeout e encerramento de descendentes.

### A-02 — Handoff realiza push e force-push [CRITICAL]

Arquivo: `third_party/specweave/src/core/session/handoff-remote.ts`

A função `pushHandoff` pode enviar a branch e publicar snapshots em `specweave-handoff` e `wip/<branch>` com `git push --force`. A função `applyHandoff` também recupera e aplica estado remoto.

**Impacto:** publicação remota e mutação de estado Git sem que a política BPoltosi de aprovação humana esteja implementada como fronteira obrigatória no módulo copiado.

**Adaptação requerida:** desabilitar operações remotas por padrão; separar preview, preparação local e publicação; exigir aprovação explícita por operação; proibir force-push por padrão; validar branch/ref de destino; exigir worktree limpa e recuperável antes de pickup/apply; registrar auditoria. Testar cenários de branch divergente, dirty worktree, remote inesperado e falha parcial.

### A-03 — Telemetria OpenSpec habilitada por padrão [HIGH]

Arquivo: `third_party/openspec/src/telemetry/index.ts`

O código contém envio de eventos anônimos ao endpoint PostHog. A própria implementação documenta modelo opt-out: na ausência de configuração de desativação, a telemetria pode permanecer habilitada. O registro `UPSTREAM.md` também identifica verificação de versão no registro npm e caminho de self-update.

**Impacto:** tráfego externo e coleta operacional não governados pela política central BPoltosi.

**Adaptação requerida:** desativar telemetria e update checks por padrão na distribuição BPoltosi; centralizar exceções em política explícita, documentada e auditável. Validar por teste de rede que a execução padrão não inicia conexões de analytics ou update.

### A-04 — Superpowers possui integração de plugin com permissões do host [HIGH]

Arquivos: `third_party/superpowers/.opencode/plugins/superpowers.js`, `third_party/superpowers/index.js`.

O plugin lê skills e injeta conteúdo no contexto do agente. O mapeamento de ferramentas expõe operações de shell, escrita, patch, leitura e busca do host OpenCode. O registro upstream documenta telemetria visual opcional no brainstorming e opção de desativação por variável de ambiente.

**Impacto:** skills e instruções upstream influenciam comportamento de agentes e podem acionar ferramentas privilegiadas do host; a cópia não equivale a isolamento.

**Adaptação requerida:** manter plugin desativado até revisão de prompts e permissões; impor policy de ferramentas no host e sandbox independente; definir `SUPERPOWERS_DISABLE_TELEMETRY=1` no ambiente de execução; validar versão exata do OpenCode e compatibilidade no Windows 10/WSL2.

### A-05 — Spec Kit e BMAD incluem superfícies de extensão e execução [HIGH]

Arquivos e registros: `third_party/spec-kit/UPSTREAM.md`, `third_party/bmad-method/UPSTREAM.md`.

Os módulos incluem execução de subprocessos, filesystem, rede/autenticação, extensões, manifests e scripts declarados. O BMAD aceita fontes externas de módulos e scripts. O registro BMAD alerta que módulos não confiáveis podem alterar comportamento dos agentes.

**Impacto:** instalação/ativação de extensões pode executar código ou introduzir instruções maliciosas, além de ampliar acesso a credenciais e rede.

**Adaptação requerida:** quarentena por padrão; allowlist de fontes e versões imutáveis; revisão de manifests/scripts; permissões mínimas; instalação e testes somente em ambiente descartável. Mapear personas BMAD como especializações dos cinco agentes existentes, sem criar novos agentes de primeiro nível.

### A-06 — Arquitetura própria ainda não materializada [HIGH]

A raiz contém somente cinco arquivos próprios e nenhum diretório de implementação próprio para agentes, policies, adapters, integrações ou testes. Não há workflows próprios de CI na árvore atual.

**Impacto:** as regras arquiteturais estão documentadas, mas ainda não existe enforcement central para impedir que módulos upstream executem fora dos limites definidos.

**Adaptação requerida:** estabelecer uma camada própria BPoltosi antes de ativar os módulos: contratos, adapters, policy engine/permissões, configurações seguras, harness de testes e CI. OpenSpec deve permanecer a autoridade única de requisitos; Spec Kitty deve operar como execução/work packages; SpecWeave deve fornecer evidências adaptadas, sem criar um segundo lifecycle de especificação.

### A-07 — Integração LiteLLM → 9Router não demonstrada [HIGH]

O mapa de integração define corretamente o caminho obrigatório `Orca/OpenCode → LiteLLM → 9Router → providers/models`, e o catálogo registra exclusões de SDKs/provedores em partes do SpecWeave e ausência de chamadas diretas em algumas varreduras. Porém, não há implementação própria de integração nem testes que provem que todos os caminhos de modelo passam pelo gateway.

**Impacto:** a regra de gateway único ainda não é uma propriedade tecnicamente comprovada do repositório.

**Adaptação requerida:** inventariar todos os pontos de chamada de modelo em cada módulo ativável; remover ou bloquear caminhos diretos; configurar aliases/Combos; adicionar testes negativos que falhem ao detectar SDK/API/CLI de provedor fora do LiteLLM.

### A-08 — Evidências de integridade e testes upstream ainda não reproduzidas [MEDIUM]

O catálogo registra manifests SHA-256 e zero mismatches para as cópias. Também informa cinco checks focados de Superpowers/OpenCode e dois checks de sintaxe aprovados. Os demais testes não foram executados; os registros apontam dependências ausentes ou bloqueios de segurança. SpecWeave não foi instalado/testado devido ao incidente de cadeia de suprimentos documentado no upstream.

**Impacto:** os hashes e resultados declarados são úteis como proveniência, mas não substituem reexecução controlada e evidência anexada ao commit atual.

**Adaptação requerida:** verificar manifests em ambiente de auditoria; pin de dependências; gerar SBOM; executar suites isoladamente em sandbox descartável após revisão de dependências e scripts; guardar logs, versões, hashes e exit codes.

## 4. Plano de validação isolada

Nenhum teste upstream foi executado nesta sessão. O checkout local não pôde ser obtido porque a resolução de `github.com` falhou no ambiente de execução. Embora Node.js, npm, Python e uv estejam disponíveis, não há cópia local do repositório para executar as suites. Docker e WSL não estão disponíveis neste ambiente. Não foram instaladas dependências, executados scripts upstream ou ativados plugins.

Sequência recomendada em ambiente descartável:

1. Verificar SHA do commit, manifests e proveniência.
2. Gerar SBOM e auditar licenças/dependências/scripts de instalação.
3. OpenSpec: testes unitários e integração; validar telemetria/update desativados.
4. Spec Kit: testes Python, filesystem policy, subprocessos, extensões e integrações.
5. Spec Kitty: testes de unidade, contratos, worktrees, Git e dependências externas.
6. BMAD: validadores de skills/manifests, scripts declarados e prompt-injection fixtures.
7. Superpowers: testes Node/OpenCode, registro de skills, bootstrap, servidor e telemetria.
8. SpecWeave: testes de ledger, verify, shell allowlist, handoff/pickup, secret scrub e sync; sem credenciais reais ou acesso remoto.
9. Executar testes negativos de bypass LiteLLM, escrita fora do workspace, acesso de rede, exposição de secrets e publicação Git.
10. Executar testes de integração e Reviewer independente somente após os gates unitários e de segurança.

Critério de aprovação: nenhum módulo pode avançar de `copied` para `adapted`, `integrated` ou `validated` sem evidência reproduzível e aprovação humana dos controles pertinentes.

## 5. Limites e decisões necessárias

- Esta é uma auditoria estática inicial baseada no inventário integral e inspeção dirigida; não é uma revisão linha a linha de todos os arquivos vendorizados.
- Compatibilidade com Windows 10, WSL2, Docker, AI Jail, Orca e OpenCode não foi testada.
- A presença de código ou testes upstream não demonstra compatibilidade com a arquitetura BPoltosi.
- Nenhum arquivo de implementação upstream foi modificado.
- Nenhuma integração, plugin, serviço, script ou comando remoto foi ativado.
- Mudanças em políticas fundamentais, matriz de risco, permissões globais ou estrutura de autoridade permanecem sujeitas à aprovação humana.

## 6. Conclusão

**Status geral: NÃO APROVADO PARA ATIVAÇÃO.**

O repositório preserva bem a proveniência e separa documentalmente os seis módulos de sua futura integração. Entretanto, a execução de shell, operações Git remotas, telemetria opt-out, extensões executáveis e ausência de enforcement próprio impedem considerar os módulos seguros ou integrados.

A próxima etapa deve ser criar a camada de controle BPoltosi e os adapters, começando pelos bloqueios A-01 e A-02. A execução dos testes deve ocorrer em checkout local descartável, com rede e credenciais controladas. Nenhuma regra fundamental deve ser alterada automaticamente.

## Referências internas

- `PROJECT_CONTEXT.md`
- `docs/architecture/INTEGRATION_MAP.md`
- `docs/architecture/MODULE_CATALOG.md`
- `docs/architecture/TRANSPOSITION_PLAN.md`
- `third_party/openspec/UPSTREAM.md`
- `third_party/spec-kit/UPSTREAM.md`
- `third_party/spec-kitty/UPSTREAM.md`
- `third_party/bmad-method/UPSTREAM.md`
- `third_party/superpowers/UPSTREAM.md`
- `third_party/specweave/UPSTREAM.md`
