[![arckhe-iclaudex — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-iclaudex/)

<h1 align="center">claudex</h1>

<p align="center">
  <strong>Duas IAs discutem o seu plano para você não precisar fazer isso.</strong><br/>
  Claude transforma sua ideia em um plano detalhado. Codex (outra IA) critica esse plano de três ângulos diferentes. Claude revisa. Eles continuam até não restar nada para corrigir. Você acompanha tudo em uma única janela de terminal.
</p>

<p align="center">
  <img src="docs/images/hero-claudex.png" alt="Claudex — planejamento inteligente com Claude + Codex" width="560"/>
</p>

<p align="center">
  <img src="docs/images/loop_lifecycle.jpg" alt="O ciclo do claudex. Rascunho, Crítica, Revisão, Pronto." width="820"/>
</p>

<p align="center">
  <a href="https://github.com/linnoff88-dev/arckhe-iclaudex"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://github.com/linnoff88-dev/arckhe-iclaudex/blob/main/LICENSE"><img src="https://img.shields.io/badge/Licença-MIT-3DA639?style=for-the-badge" alt="MIT"/></a>
</p>

---

## O que você recebe

- **Um plano que já foi contestado.** Você começa com uma linha. Você termina com um plano numerado que sobreviveu a rodadas de questionamento cruzado.
- **Duas IAs se verificando mutuamente.** Claude é o escritor. Codex é o revisor. Nenhum dos dois tem a última palavra sozinho.
- **Três chapéus de revisor diferentes.** Rodada 1 pensa como um engenheiro sênior. Rodada 2 pensa como um especialista em segurança. Rodada 3 pensa como alguém de ops. Assim você não deixa escapar nenhuma categoria de problema.
- **Uma janela, sem babysitting.** Você digita um slash command. Vai embora. Volta para um plano pronto e um resumo limpo do que mudou em cada rodada.

## Para quem é

O Claudex é uma ferramenta de desenvolvedor. Você vai se sentir confortável se:

- Já usa o **Claude Code** (o CLI oficial da Anthropic).
- Está disposto a rodar alguns comandos de terminal para instalar as dependências.
- Tem uma conta **ChatGPT Plus, Pro, Team ou Enterprise** (o Codex autentica com isso).

---

## Como parece na prática

```
$ /claudex:plan adicionar datas de expiração aos meus links

  Quer que eu faça perguntas para afinar o tema, ou pode começar?
    → Me entreviste primeiro
    → Iniciar o loop agora

  Rodada 1 de 3, Revisão de engenheiro sênior
        Codex: 5 achados (2 alto, 3 médio)
  Rodada 2 de 3, Revisão de segurança e integridade de dados
        Codex: 1 alto, 1 baixo
  Rodada 3 de 3, Revisão de Ops e SRE
        Codex: nenhum achado substantivo
  LGTM. Plano bloqueado.

  Plano: PLAN.md
  Log:  .claude/claudex/<id>.log
```

Você digitou um comando. Assistiu três personas diferentes questionarem o plano de três ângulos até não sobrar nada para questionar. Saiu com um plano validado. Não tocou no teclado entre o primeiro comando e a saída final.

Isso é o claudex.

---

## Por baixo do capô

Dois slash commands ligados por um Stop hook do Claude Code, mais quatro comandos utilitários. O Stop hook é o único mecanismo no Claude Code capaz de forçar um loop autônomo. O Claudex o usa para manter Claude e Codex em diálogo até o trabalho estar pronto.

| Comando | Modo | Comportamento |
|---|---|---|
| `/claudex:plan [flags] <feature>` | Modo de planejamento | Opcionalmente entrevista você para afinar o tema, então Claude escreve `PLAN.md`, Codex pressiona de forma adversarial, Claude revisa. Cada rodada usa uma persona de revisor diferente. Repete até LGTM ou N rodadas. |
| `/claudex:review` | Modo de revisão | Codex revisa o diff. Achados e correções propostas são escritos em `reviews/`. **Somente leitura na v1.** |
| `/claudex:status` | utilitário | Imprime o modo, fase, rodada, tempo decorrido e contagem de severidade por rodada do loop atual. Somente leitura. |
| `/claudex:doctor` | utilitário | Diagnóstico de pré-voo. Verifica bash, Codex CLI, integridade dos arquivos do plugin, hook fail-open. Rode após a instalação. |
| `/claudex:cancel` | utilitário | Cancela o loop ativo de forma segura. |
| `/claudex:rollback` | utilitário | Limpeza nuclear de todos os arquivos de estado. |

### Flags do modo de planejamento

| Flag | Efeito |
|---|---|
| `--rounds N` | Substitui o número máximo de rodadas (padrão: 3). Opções comuns: 3 (padrão, rápido), 5 (mais aprofundado), 7+ (alto risco). |
| `--from-draft` | Usa o `PLAN.md` existente na raiz do projeto em vez de criar um do zero. O arquivo deve existir e não estar vazio. |
| `--skip-interview` | Pula a oferta de entrevista e inicia o loop imediatamente. |

### Exemplos

```
/claudex:plan adicionar datas de expiração aos meus links               # 3 rodadas padrão, entrevista oferecida
/claudex:plan --rounds 5 migrar auth para Clerk                         # 5 rodadas, mais aprofundado
/claudex:plan --from-draft refatorar o pipeline de cobrança             # usa o PLAN.md existente
/claudex:plan --skip-interview --rounds 3 corrigir o bug de auth        # pula a entrevista
```

## Por que é diferente de Claude solo ou Codex solo

A maioria dos plugins de "loop de IA" para o Claude Code só faz revisão de código. O modo de planejamento é o desbloqueio maior. Ter o Codex pressionando um *design* antes de você escrever uma linha de código é o movimento que mais rende ao longo do tempo. Duas rodadas e seu plano está blindado. Você não escreveu nenhum código. Essa é a mágica.

E as rodadas não são idênticas. Cada rodada coloca o Codex em um revisor diferente:

![Três revisores, um loop. Engenheiro sênior, segurança, ops/SRE.](docs/images/persona_rotation.jpg)

- **Rodada 1, o engenheiro sênior.** Caça falhas de design e suposições quebradas.
- **Rodada 2, o revisor de segurança e integridade de dados.** Lacunas de auth, race conditions, recuperação de falhas parciais, perda de dados.
- **Rodada 3+, o revisor de ops e SRE.** Segurança de rollback, observabilidade, rollout gradual, versões concorrentes.

Se `--rounds N` ultrapassar três, a persona de ops aprofunda nas rodadas seguintes em vez de se tornar genérica.

## Pré-requisitos

Antes de instalar o claudex, você precisa:

| Requisito | Por quê | Como obter |
|---|---|---|
| **Claude Code** | Onde o claudex roda | https://docs.claude.com/en/docs/claude-code |
| **Node.js 18.18+** | O Codex CLI é um app Node | https://nodejs.org/ ou use `nvm` |
| **Codex CLI** | claudex chama `codex exec` diretamente | `npm install -g @openai/codex` |
| **ChatGPT Plus ou superior** | Codex autentica com sua conta ChatGPT | https://chatgpt.com/ |
| **Bash** | Hooks e scripts são bash | Nativo no macOS e Linux. Windows precisa do WSL. |
| **`codex login`** | Autentica o Codex CLI | Rode `codex login` após a instalação (abre um navegador) |

### Companheiro recomendado (não obrigatório)

[`openai/codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) é o plugin oficial do Codex para Claude Code. Adiciona os slash commands `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` e `/codex:setup`.

Para instalar:

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

O claudex funciona sem ele (invocamos o CLI `codex` diretamente), mas usar os dois juntos é a experiência completa.

## Instalação

### Caminho rápido (um comando verifica tudo)

```bash
git clone https://github.com/linnoff88-dev/arckhe-iclaudex.git ~/claudex
cd ~/claudex
bash install.sh
```

O `install.sh` verifica cada pré-requisito, instala o Codex CLI se estiver faltando, aponta para `codex login` se necessário, e roda os testes de validação de plataforma ao final. Pode ser reexecutado a qualquer momento para reconfirmar o setup.

Depois que reportar verde, adicione o plugin ao seu projeto:

```bash
# dentro da raiz do seu projeto, em uma sessão Claude Code:
cp -r ~/claudex .claude/plugins/claudex
/reload-plugins
```

Ou faça um symlink para as atualizações ficarem sincronizadas:

```bash
mkdir -p .claude/plugins
ln -s ~/claudex .claude/plugins/claudex
/reload-plugins
```

### Verificar

```bash
/claudex:doctor
```

Roda o diagnóstico de pré-voo dentro do Claude Code. Se algo estiver vermelho, corrija antes de executar um loop real. O mesmo diagnóstico também roda como script shell:

```bash
bash .claude/plugins/claudex/scripts/doctor.sh
```

## Experimente

Em uma sessão Claude Code dentro de qualquer projeto git:

```
/claudex:plan adicionar um sistema de feature flag a este app
```

Escolha "Me entreviste primeiro" quando solicitado, responda três perguntas curtas e acompanhe o loop. Claude escreve `PLAN.md`. O Stop hook dispara quando Claude tenta terminar o turno. O hook escreve um script runner que chama o Codex com o prompt de engenheiro sênior da rodada 1. Claude executa o script, lê os achados do Codex e revisa o `PLAN.md` (se houver achados relevantes) ou marca o loop como feito.

Você acompanha tudo em uma janela do Claude Code.

## Como funciona (versão de 60 segundos)

```
USUÁRIO /claudex:plan <tema>
   ↓
O slash command opcionalmente entrevista o usuário, escreve o arquivo de estado, pede ao Claude para escrever PLAN.md
   ↓
Claude escreve PLAN.md, tenta terminar o turno
   ↓
Stop hook dispara → BLOQUEIA com "rode o script runner"
   ↓
Claude roda o runner → Codex retorna achados adversariais (persona da rodada N)
   ↓
Claude lê os achados: revisa PLAN.md OU chama mark-done
   ↓
Tenta terminar o turno novamente
   ↓
Stop hook dispara → verifica o sinal:
   - sem-achados-relevantes  → PERMITE, imprime resumo final
   - máximo de rodadas atingido → PERMITE, imprime preocupações restantes
   - senão                   → incrementa rodada, rotaciona persona, BLOQUEIA com nova rodada
```

O Stop hook é fail-open em todo lugar. Qualquer erro retorna `{"decision":"approve"}` para que o usuário nunca fique preso. Leia [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md) para o detalhamento completo.

## Configuração

| Variável | Padrão | O que faz |
|---|---|---|
| `CLAUDEX_MAX_PLAN_ROUNDS` | 3 | Máximo de rodadas do loop de planejamento antes de parar |
| `CLAUDEX_MAX_REVIEW_ROUNDS` | 3 | Máximo de rodadas do loop de revisão (v2) |
| `CLAUDEX_STALE_MINUTES` | 15 | Loops mais antigos que isso são limpos automaticamente na próxima invocação |
| `CLAUDEX_STATE_DIR` | `.claude/claudex` | Localização do diretório de estado |

## Expectativa de custo

Cada rodada do modo de planejamento é uma revisão completa do Codex sobre o `PLAN.md`. Na prática isso é ~25–30k tokens do Codex por rodada. Com as 3 rodadas padrão, espere **~75–90k tokens por `/claudex:plan`**. O Codex autentica com sua conta ChatGPT, então a cobrança vai para o seu plano ChatGPT Plus / Pro / Team / Enterprise, não para o claudex. Se você tem um rate limit apertado, use `--rounds 2` para temas simples e reserve `--rounds 5+` para designs de alto risco.

## Segurança

O plugin é projetado para falhar de forma segura em todo lugar. Você nunca vai ficar preso em um loop quebrado. Veja [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md) para a lista completa do que o claudex faz e NÃO faz.

Destaques:

- Hook falha de forma segura em todo erro (ERR trap instalado no topo)
- Modo de planejamento só escreve em `PLAN.md` e `.claude/claudex/`
- **Modo de revisão v1 é somente leitura.** Ele NÃO edita seu código
- Loops concorrentes detectados e recusados (baseado em fase, não em presença de arquivo)
- Loops obsoletos limpos automaticamente após 15 min
- Escritas de estado atômicas (tmp + rename)
- Transições de fase CAS previnem race conditions

## Documentação

- [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md). Explicação técnica completa. Ciclo de vida do loop, máquina de estados, padrões fail-open.
- [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md). Garantias e não-garantias explícitas. Leia antes de instalar.
- [`docs/V2_DESIGN.md`](plugins/claudex/docs/V2_DESIGN.md). Design para o modo de revisão com auto-apply v2 (não construído na v1).

## Testes

```bash
# Fase 0: confirma que os comportamentos da plataforma funcionam na sua máquina (50 verificações)
bash plugins/claudex/tests/platform-validation.sh

# Smoke test: simula o ciclo de vida completo sem invocar o Codex (60 verificações)
bash plugins/claudex/tests/smoke-test.sh

# E2E sintético: chamadas reais ao Codex contra um repositório descartável (19 verificações, custa alguns centavos em tokens)
bash plugins/claudex/tests/synthetic-e2e.sh
```

Todos os três devem passar antes de confiar o claudex em um projeto real.

## Estrutura do projeto

```
claudex/
├── .claude-plugin/marketplace.json   # Manifesto do marketplace
├── plugins/claudex/
│   ├── .claude-plugin/plugin.json    # Manifesto do plugin
│   ├── commands/
│   │   ├── plan.md                   # /claudex:plan (com entrevista)
│   │   ├── review.md                 # /claudex:review
│   │   ├── status.md                 # /claudex:status
│   │   ├── doctor.md                 # /claudex:doctor
│   │   ├── cancel.md                 # /claudex:cancel
│   │   └── rollback.md               # /claudex:rollback
│   ├── hooks/
│   │   ├── hooks.json                # Registro do Stop hook
│   │   └── stop-hook.sh              # Motor do ciclo de vida, fail-open em todo lugar
│   ├── scripts/
│   │   ├── start-loop.sh             # Configura o estado, recusa loops concorrentes
│   │   ├── mark-done.sh              # Claude chama isso para sinalizar LGTM
│   │   ├── status.sh                 # Implementa /claudex:status
│   │   ├── doctor.sh                 # Implementa /claudex:doctor
│   │   ├── cancel-loop.sh
│   │   ├── rollback-loop.sh
│   │   ├── state-helpers.sh          # Escrita atômica, CAS, sweeper, lockfile
│   │   ├── personas.sh               # Personas de revisor por rodada
│   │   └── prompts/                  # Instruções com templates
│   ├── tests/
│   │   ├── platform-validation.sh
│   │   ├── smoke-test.sh
│   │   └── synthetic-e2e.sh
│   └── docs/
└── docs/images/                      # Diagramas do README
```

## Resolução de problemas

**`/claudex` não aparece na minha lista de slash commands.**
Você pulou o `/reload-plugins` após colocar o plugin, ou a pasta do plugin não está onde o Claude Code espera. Confirme que `.claude/plugins/claudex/.claude-plugin/plugin.json` existe. Então rode `/reload-plugins`.

**`codex exec` falha com "auth required" ou similar.**
Rode `codex login` em um terminal normal. Ele abre um navegador. Entre com sua conta ChatGPT (Plus ou superior).

**`/claudex:doctor` sinaliza algo em vermelho.**
O doctor nomeia explicitamente a verificação que falhou. As mais comuns: `codex` não está no PATH (instale o CLI), diretório de estado sem permissão de escrita (verifique as permissões), arquivo do plugin faltando (clone novamente ou `/reload-plugins`).

**O hook dispara mas o Claude não continua o loop.**
Verifique `.claude/claudex/log` em busca de entradas de ERR-trap. Causa mais provável: o script runner imprimiu um erro do Codex CLI. Rode `bash .claude/claudex/<id>-runner.sh` manualmente para ver o que o Codex disse.

**Um loop está travado e `/claudex:cancel` não ajudou.**
Use `/claudex:rollback` para apagar todos os arquivos de estado. Então inicie um loop novo.

**Quero depurar o que o hook está fazendo.**
Defina `CLAUDEX_VERBOSE=1` no seu ambiente antes de invocar `/claudex`. Os logs serão mais detalhados em `.claude/claudex/log`.

## Licença

MIT. Veja [`LICENSE`](LICENSE).
