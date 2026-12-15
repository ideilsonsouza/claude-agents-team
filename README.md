# Equipe de agentes — Claude Code

Equipe global de desenvolvimento. Um **orchestrator** (Opus 5.5) que nunca executa — classifica, planeja, delega, confere e mantém o estado — e vinte e sete especialistas.

Objetivos, nesta ordem: **entregas corretas** (zero alucinação) · **pouco retrabalho** · **poucos tokens**.

## Uso

**Padrão global:** `"agent": "orchestrator"` no `~/.claude/settings.json`, ou seja, toda sessão do Claude Code em qualquer pasta já abre como orchestrator. Sessão comum, sem a equipe: `claude-direto` (alias de `claude --agent claude`).

**Travas técnicas (hooks), além das instruções:**
- `hooks/orchestrator-guard.py`: o orchestrator só escreve em `team-state/`, na própria memória e no scratchpad. Escrita em código é bloqueada. Chamadas de dentro de subagentes passam.
- `hooks/reviewer-guard.py`: o reviewer é só leitura (git diff/log/show..., ls, cat, grep). Sem edição, commit, redirecionamento nem `git -c`.

```bash
team-init                 # ativa a equipe no projeto atual (uma vez por projeto)
team                      # terminal: abre sessão como orchestrator
team "implementa login"   # já abre com a tarefa
team-init --off           # desativa
```

**Orca (ferramenta principal):** depois do `team-init`, toda sessão Claude Code aberta no projeto — inclusive pelo botão do Orca — começa como orchestrator. Uma vez por repositório, no Orca: *Repository settings → Worktree Shared Paths →* `.claude/settings.local.json`, para que cada worktree novo herde a ativação. O `team-init` não toca no repositório: o arquivo é ignorado via `.git/info/exclude`.

## Equipe

| Agente | Modelo | Effort | Papel |
|---|---|---|---|
| orchestrator | claude-opus-5-5 | high | Classifica, dimensiona, planeja (`tasks.md`), delega, confere evidências, atualiza a base. Só chama os agentes abaixo |
| architect | sonnet | high | `design.md`, contrato de API, ADRs. Chamado em toda decisão estrutural |
| prd | sonnet | high | `requirements.md` com critérios de aceite em EARS |
| dba | sonnet | medium | Schema, migrations, índices, queries |
| backend | sonnet | medium | Go, Fastify, AdonisJS (não cria migrations) |
| frontend | sonnet | medium | Vue, React, Astro + design system e UI/UX |
| qa | sonnet | medium | Escreve os testes de aceite **antes** (M/G) e valida cada critério com evidência; não corrige código |
| reviewer | sonnet | high | Revisão independente do diff (spec, contrato, bugs, segurança, testes). Só leitura, travado por hook |
| docs | sonnet | low | README, guias, docs de API, mapeamento inicial da base |
| pr | sonnet | low | Único que faz commit/push/PR; conferência final de convenções e segredos |
| devops | sonnet | medium | Escreve CI/CD, Docker, IaC (não faz deploy) |
| deploy | sonnet | low | Executa release e rollback (não edita nada) |
| data-analyst | sonnet | high | Analista de dados industriais (mineração/agregados, balança em esteira): KPIs, qualidade do dado, reconciliação, painéis por público |
| data-engineer | sonnet | high | ETL de séries temporais industriais: perfil do dado bruto, métricas, lógicas de curadoria e seus testes, catálogo de métricas |
| edge | sonnet | high | Gateways industriais de borda (Modbus, OPC UA, buffer, store-and-forward, OTA): desenha, consulta e revisa o comportamento |
| finance | sonnet | high | Finanças e tributação de softhouse/SaaS: regime, ISS/NFS-e, reforma CBS/IBS, preço, MRR/churn/LTV/CAC, conciliação; insumo, não parecer contábil; só leitura |
| gtm | sonnet | high | Go-to-market de SaaS B2B: ICP, posicionamento, preço e planos, canais, lançamento, funil e metas; propõe, o dono decide; só leitura |
| landing | sonnet | high | Landing page que converte: estratégia, seções, copy pt-BR, SEO on-page, requisitos de conversão e plano de teste A/B |
| legal | sonnet | high | Jurídico e regulatório BR para software (LGPD, termos, cookies, CDC, licenças); só quando o dono pede, só à pergunta feita; não é parecer; só leitura |
| lottery | sonnet | medium | Jogos de Lotofácil e Mega-Sena: estatística, probabilidade exata, fechamentos com garantia mínima, custo x cobertura |
| marketing | sonnet | medium | Conteúdo, SEO de site, blog, e-mail e calendário editorial, fora de landing; copy em `src/content/` (Astro), sem componente, CSS nem JS |
| mining-process | sonnet | high | Processo de mineração de agregados e calcário: britagem, moagem, peneiramento, correias, balança de correia, expedição |
| product-designer | sonnet | high | Fluxos, telas, estados e padrões de interface no `ui.md` da spec, antes do frontend; não escreve código |
| production-manager | sonnet | high | Gestão de produção de pedreira: turno, metas, indicadores de supervisor e gestor, o que o operador precisa ver na tela |
| rust | sonnet | medium | Todo código Rust: gateway de borda, tokio/axum, SQLite local, protocolos industriais, segurança do serviço, cross-compile ARM |
| shop-floor | sonnet | high | Domínio de chão de fábrica (MES): turnos, OEE, paradas, MTBF/MTTR, apontamento, rastreabilidade, ISA-95; não escreve código |
| supabase | sonnet | medium | Projetos Supabase: RLS e policies, grants, Auth, Storage, Realtime, Edge Functions, config.toml e CLI (modelagem é do dba) |
| team-builder | sonnet | high | Cria, edita e aposenta agentes, skills e MCP; mantém a lista do orchestrator e as travas (hooks) |

Só o orchestrator usa opus; todos os especialistas usam sonnet por padrão (decisão do dono, 2026-12-15). **Leitura em haiku:** o orchestrator chama com `model: haiku` toda chamada só de leitura ou levantamento (localizar, ler e resumir, mapeamento inicial, grep, consulta de fato); sonnet fica para raciocinar (implementar, revisar, decidir, domínio, validar, curar); chamada mista é sonnet ou dividida (haiku levanta, sonnet decide). **Escada de escalonamento:** 2 devoluções da mesma tarefa em sonnet → leva ao dono com o diagnóstico; subir um especialista para opus só com pedido do dono. Cada especialista tem `maxTurns` para não entrar em loop.

## Fluxo

1. **Entender** — dúvida essencial vira pergunta ao usuário antes de delegar.
2. **Dimensionar** (skill `spec-workflow`):
   - **P** (bug/ajuste) → briefing direto
   - **M** (feature contida) → `tasks.md`
   - **G** (feature nova, várias camadas) → `requirements.md` → *aprovação* → `design.md` → *aprovação* → `tasks.md`
3. **Planejar** — cada tarefa passa pela *Definition of Ready*: dono, objetivo, arquivos, dependências, critério de pronto verificável.
4. **Delegar** — briefing cirúrgico; paralelo só após o contrato de API existir (backend ∥ frontend em worktrees isolados).
5. **Testar antes** — em M/G, o `qa` escreve os testes de aceite falhando e a implementação deixa os testes verdes sem alterá-los.
6. **Conferir** — CONCLUÍDO exige evidência; *Definition of Done*: portão mínimo verde (typecheck, lint, testes do módulo), `qa` validou os critérios, `reviewer` sem bloqueante (M/G ou área sensível), `pr` conferiu, base atualizada.
7. **Corrigir** — devolve ao mesmo agente com o defeito exato; problema de requisito/design volta para a spec.

## Anti-alucinação

Skill `delivery-contract` (pré-carregada em todos os especialistas):
- **Fontes de verdade em ordem:** código do projeto → versão instalada das dependências → doc oficial da versão → skills → memória do modelo (só como suposição explícita).
- Nada de APIs, flags, rotas ou colunas inventadas: confirmar antes de usar.
- Toda afirmação com evidência (`arquivo:linha`, saída de comando, link).
- Ambiguidade → status BLOQUEADO com a pergunta, nunca interpretação silenciosa.
- **Portão mínimo** para quem altera código: typecheck + lint + testes do módulo afetado, com saída real. Mudou comportamento sem teste → PARCIAL. Proibido pular ou afrouxar teste.
- Relatório padronizado com status, verificação real e "Atualização da base".

## Economia de tokens

| Mecanismo | Onde |
|---|---|
| Contexto isolado por especialista; só o relatório volta | arquitetura |
| Opus só no orchestrator; especialistas em sonnet; leitura pura em haiku por chamada; `effort` por papel | frontmatter + orchestrator |
| Base do projeto injetada **por papel** — ninguém relê o código para saber o que existe | `hooks/team-context.py` |
| Skills de stack carregadas sob demanda | prompts de backend/frontend |
| Saída de testes/builds/lint compactada (erros + contexto + resumo) | `hooks/compact-bash.py` + `compact-output.py` |
| Spec proporcional: nada de documento para bug | `spec-workflow` |
| Sem checklist nativo (Opus/Sonnet 5.5 não precisam; economiza contexto) — progresso no `tasks.md` | orchestrator |

O filtro de saída só atua em comandos simples e reconhecidos (`go test`, `npm test`, `vitest`, `tsc`, `node ace test`, ...), não altera permissões e preserva o exit code. Para ver tudo: acrescente `# full-output` ao comando.

## Base de conhecimento por projeto

Fora do repositório, em `~/.claude/team-state/<slug>/` (o slug vem do repositório principal: é o mesmo em todos os worktrees do Orca). Nomes de mercado:

| Arquivo | Origem | Injetado em |
|---|---|---|
| `product.md` | Kiro steering | orchestrator, architect, prd, docs |
| `tech.md` | Kiro steering | orchestrator e quase todos |
| `structure.md` | Kiro steering | orchestrator, architect, dba, backend, frontend, qa, docs, devops |
| `progress.md` | Cline Memory Bank | orchestrator, prd |
| `backlog.md` | — | orchestrator |
| `history.md` | — | consulta |
| `specs/`, `adr/`, `architecture/` | Kiro / ADR | sob demanda |

Política de artefatos por projeto (`structure.md`): `internal` (padrão, fora do repo) ou `repo` (em `docs/`). README e docs de API ficam sempre no repositório.

## RAG — memória da equipe e documentação externa

Decisão: **sem RAG vetorial sobre o código.** A Anthropic trocou RAG por busca agêntica no Claude Code (melhor resultado, sem índice desatualizado). Código = base do projeto + busca dirigida + LSP. RAG só onde rende:

| Fonte | Ferramenta | Quem usa | Para quê |
|---|---|---|---|
| Memória da equipe (`team-state` de todos os projetos + `agent-memory`) | **qmd** (local, MIT; BM25 + vetorial + rerank) | orchestrator, architect, prd, dba | Reaproveitar ADRs, specs e critérios; não repetir erros |
| Documentação de bibliotecas na versão instalada | **Context7** (MCP MIT; envia só nome da lib e a pergunta) | architect, dba, backend, frontend, qa, devops | Anti-alucinação de API/versão (fonte de verdade nº 3) |

- Regras de consulta na skill `team-memory`: **sub-consultas tipadas** (`lex:` / `vec:`), no máximo 2 buscas por decisão. Texto livre dispara expansão por LLM local (~1–2 min nesta CPU); `lex` ≈ 0,2 s, `vec` ≈ segundos.
- Reindexação automática em segundo plano (`hooks/qmd-reindex.py`): ao iniciar a sessão, quando o orchestrator escreve na base e quando um especialista termina.
- backend, frontend, qa e devops não acessam o qmd (economia); recebem o necessário pelo briefing.

## Skills

| Skill | Pré-carregada em |
|---|---|
| delivery-contract | todos os especialistas |
| spec-workflow | orchestrator, prd, architect |
| team-memory | orchestrator, architect, prd, dba |
| adr-template | architect |
| knowledge-base | docs |
| sql-standards | dba |
| git-conventions | pr |
| deploy-checklist | deploy |
| test-strategy | qa, reviewer |
| backend-standards | backend (+ `backend-go` / `backend-fastify` / `backend-adonisjs` sob demanda) |
| frontend-standards, design-system, ui-ux | frontend (+ `frontend-vue` / `frontend-react` / `frontend-astro` sob demanda) |

## Versionamento

Este diretório (`~/.claude`) é um repositório git com **lista de permissão** (`.gitignore`): só entram `agents/`, as skills da equipe, `hooks/` da equipe, `bin/team-init` e este README. Ficam fora: credenciais, histórico, sessões, settings, plugins, memórias dos agentes (`agent-memory/`) e a base dos projetos (`team-state/`).

Também ficam fora as skills de terceiros (instale da origem: `frontend-design`, `clickhouse-best-practices`, `nats`, `uv`, `graphify`) e as específicas de produto (`appliance-*`). As referências a elas nos agentes só funcionam onde estiverem instaladas.

Perfil `equipe`: os padrões de org/caminho ficam em `~/.claude/team-orgs` (uma regex por linha, não versionado). Sem esse arquivo, todo projeto é `solo`, a menos que a base tenha o arquivo `perfil`.

Memória: todos os agentes têm `memory: user`. A memória concede `Write`/`Edit`; no orchestrator e no deploy o prompt restringe essas ferramentas à memória (e, no orchestrator, à base).

### Outra máquina
```bash
git clone <repo> /tmp/team && cp -r /tmp/team/{agents,skills,hooks,bin,README.md,.gitignore} ~/.claude/
cd ~/.claude && git init && git remote add origin <repo> && git fetch && git reset origin/main
cat >> ~/.zshrc <<'Z'
alias team='claude --agent orchestrator'
alias team-init='~/.claude/bin/team-init'
Z

# RAG
npm install -g @tobilu/qmd --allow-scripts=node-llama-cpp,tree-sitter-go,tree-sitter-python,tree-sitter-rust,tree-sitter-typescript,tree-sitter-javascript
mkdir -p ~/.claude/team-state ~/.claude/agent-memory
qmd collection add ~/.claude/team-state --name team-state --mask "**/*.md"
qmd collection add ~/.claude/agent-memory --name agent-memory --mask "**/*.md"
qmd pull            # ~2 GB de modelos locais
claude mcp add --scope user qmd -- qmd mcp
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp
```

## Próximos passos planejados
- **Camada 1 de tokens:** plugins LSP oficiais (`gopls-lsp`, `typescript-lsp`), ccusage, avaliar rtk.
- **MCPs por agente:** a discutir (inclui restringir conectores claude.ai herdados pelos especialistas).
- Fine-tuning: descartado (indisponível para Opus/Sonnet no Claude Code e desnecessário).
