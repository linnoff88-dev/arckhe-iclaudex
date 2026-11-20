<h1 align="center">claudex</h1>

<p align="center">
  <strong>Duas IAs discutem o seu plano para vocÃª nÃ£o precisar fazer isso.</strong><br/>
  Claude transforma sua ideia em um plano detalhado. Codex (outra IA) critica esse plano de trÃªs Ã¢ngulos diferentes. Claude revisa. Eles continuam atÃ© nÃ£o restar nada para corrigir. VocÃª acompanha tudo em uma Ãºnica janela de terminal.
</p>

<p align="center">
  <img src="docs/images/hero-claudex.png" alt="Claudex â€” planejamento inteligente com Claude + Codex" width="560"/>
</p>

<p align="center">
  <img src="docs/images/loop_lifecycle.jpg" alt="O ciclo do claudex. Rascunho, CrÃ­tica, RevisÃ£o, Pronto." width="820"/>
</p>

<p align="center">
  <a href="https://github.com/inematds/iclaudex"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://github.com/inematds/iclaudex/blob/main/LICENSE"><img src="https://img.shields.io/badge/LicenÃ§a-MIT-3DA639?style=for-the-badge" alt="MIT"/></a>
</p>

---

## O que vocÃª recebe

- **Um plano que jÃ¡ foi contestado.** VocÃª comeÃ§a com uma linha. VocÃª termina com um plano numerado que sobreviveu a rodadas de questionamento cruzado.
- **Duas IAs se verificando mutuamente.** Claude Ã© o escritor. Codex Ã© o revisor. Nenhum dos dois tem a Ãºltima palavra sozinho.
- **TrÃªs chapÃ©us de revisor diferentes.** Rodada 1 pensa como um engenheiro sÃªnior. Rodada 2 pensa como um especialista em seguranÃ§a. Rodada 3 pensa como alguÃ©m de ops. Assim vocÃª nÃ£o deixa escapar nenhuma categoria de problema.
- **Uma janela, sem babysitting.** VocÃª digita um slash command. Vai embora. Volta para um plano pronto e um resumo limpo do que mudou em cada rodada.

## Para quem Ã©

O Claudex Ã© uma ferramenta de desenvolvedor. VocÃª vai se sentir confortÃ¡vel se:

- JÃ¡ usa o **Claude Code** (o CLI oficial da Anthropic).
- EstÃ¡ disposto a rodar alguns comandos de terminal para instalar as dependÃªncias.
- Tem uma conta **ChatGPT Plus, Pro, Team ou Enterprise** (o Codex autentica com isso).

---

## Como parece na prÃ¡tica

```
$ /claudex:plan adicionar datas de expiraÃ§Ã£o aos meus links

  Quer que eu faÃ§a perguntas para afinar o tema, ou pode comeÃ§ar?
    â†’ Me entreviste primeiro
    â†’ Iniciar o loop agora

  Rodada 1 de 3, RevisÃ£o de engenheiro sÃªnior
        Codex: 5 achados (2 alto, 3 mÃ©dio)
  Rodada 2 de 3, RevisÃ£o de seguranÃ§a e integridade de dados
        Codex: 1 alto, 1 baixo
  Rodada 3 de 3, RevisÃ£o de Ops e SRE
        Codex: nenhum achado substantivo
  LGTM. Plano bloqueado.

  Plano: PLAN.md
  Log:  .claude/claudex/<id>.log
```

VocÃª digitou um comando. Assistiu trÃªs personas diferentes questionarem o plano de trÃªs Ã¢ngulos atÃ© nÃ£o sobrar nada para questionar. Saiu com um plano validado. NÃ£o tocou no teclado entre o primeiro comando e a saÃ­da final.

Isso Ã© o claudex.

---

## Por baixo do capÃ´

Dois slash commands ligados por um Stop hook do Claude Code, mais quatro comandos utilitÃ¡rios. O Stop hook Ã© o Ãºnico mecanismo no Claude Code capaz de forÃ§ar um loop autÃ´nomo. O Claudex o usa para manter Claude e Codex em diÃ¡logo atÃ© o trabalho estar pronto.

| Comando | Modo | Comportamento |
|---|---|---|
| `/claudex:plan [flags] <feature>` | Modo de planejamento | Opcionalmente entrevista vocÃª para afinar o tema, entÃ£o Claude escreve `PLAN.md`, Codex pressiona de forma adversarial, Claude revisa. Cada rodada usa uma persona de revisor diferente. Repete atÃ© LGTM ou N rodadas. |
| `/claudex:review` | Modo de revisÃ£o | Codex revisa o diff. Achados e correÃ§Ãµes propostas sÃ£o escritos em `reviews/`. **Somente leitura na v1.** |
| `/claudex:status` | utilitÃ¡rio | Imprime o modo, fase, rodada, tempo decorrido e contagem de severidade por rodada do loop atual. Somente leitura. |
| `/claudex:doctor` | utilitÃ¡rio | DiagnÃ³stico de prÃ©-voo. Verifica bash, Codex CLI, integridade dos arquivos do plugin, hook fail-open. Rode apÃ³s a instalaÃ§Ã£o. |
| `/claudex:cancel` | utilitÃ¡rio | Cancela o loop ativo de forma segura. |
| `/claudex:rollback` | utilitÃ¡rio | Limpeza nuclear de todos os arquivos de estado. |

### Flags do modo de planejamento

| Flag | Efeito |
|---|---|
| `--rounds N` | Substitui o nÃºmero mÃ¡ximo de rodadas (padrÃ£o: 3). OpÃ§Ãµes comuns: 3 (padrÃ£o, rÃ¡pido), 5 (mais aprofundado), 7+ (alto risco). |
| `--from-draft` | Usa o `PLAN.md` existente na raiz do projeto em vez de criar um do zero. O arquivo deve existir e nÃ£o estar vazio. |
| `--skip-interview` | Pula a oferta de entrevista e inicia o loop imediatamente. |

### Exemplos

```
/claudex:plan adicionar datas de expiraÃ§Ã£o aos meus links               # 3 rodadas padrÃ£o, entrevista oferecida
/claudex:plan --rounds 5 migrar auth para Clerk                         # 5 rodadas, mais aprofundado
/claudex:plan --from-draft refatorar o pipeline de cobranÃ§a             # usa o PLAN.md existente
/claudex:plan --skip-interview --rounds 3 corrigir o bug de auth        # pula a entrevista
```

## Por que Ã© diferente de Claude solo ou Codex solo

A maioria dos plugins de "loop de IA" para o Claude Code sÃ³ faz revisÃ£o de cÃ³digo. O modo de planejamento Ã© o desbloqueio maior. Ter o Codex pressionando um *design* antes de vocÃª escrever uma linha de cÃ³digo Ã© o movimento que mais rende ao longo do tempo. Duas rodadas e seu plano estÃ¡ blindado. VocÃª nÃ£o escreveu nenhum cÃ³digo. Essa Ã© a mÃ¡gica.

E as rodadas nÃ£o sÃ£o idÃªnticas. Cada rodada coloca o Codex em um revisor diferente:

![TrÃªs revisores, um loop. Engenheiro sÃªnior, seguranÃ§a, ops/SRE.](docs/images/persona_rotation.jpg)

- **Rodada 1, o engenheiro sÃªnior.** CaÃ§a falhas de design e suposiÃ§Ãµes quebradas.
- **Rodada 2, o revisor de seguranÃ§a e integridade de dados.** Lacunas de auth, race conditions, recuperaÃ§Ã£o de falhas parciais, perda de dados.
- **Rodada 3+, o revisor de ops e SRE.** SeguranÃ§a de rollback, observabilidade, rollout gradual, versÃµes concorrentes.

Se `--rounds N` ultrapassar trÃªs, a persona de ops aprofunda nas rodadas seguintes em vez de se tornar genÃ©rica.

## PrÃ©-requisitos

Antes de instalar o claudex, vocÃª precisa:

| Requisito | Por quÃª | Como obter |
|---|---|---|
| **Claude Code** | Onde o claudex roda | https://docs.claude.com/en/docs/claude-code |
| **Node.js 18.18+** | O Codex CLI Ã© um app Node | https://nodejs.org/ ou use `nvm` |
| **Codex CLI** | claudex chama `codex exec` diretamente | `npm install -g @openai/codex` |
| **ChatGPT Plus ou superior** | Codex autentica com sua conta ChatGPT | https://chatgpt.com/ |
| **Bash** | Hooks e scripts sÃ£o bash | Nativo no macOS e Linux. Windows precisa do WSL. |
| **`codex login`** | Autentica o Codex CLI | Rode `codex login` apÃ³s a instalaÃ§Ã£o (abre um navegador) |

### Companheiro recomendado (nÃ£o obrigatÃ³rio)

[`openai/codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) Ã© o plugin oficial do Codex para Claude Code. Adiciona os slash commands `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` e `/codex:setup`.

Para instalar:

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

O claudex funciona sem ele (invocamos o CLI `codex` diretamente), mas usar os dois juntos Ã© a experiÃªncia completa.

## InstalaÃ§Ã£o

### Caminho rÃ¡pido (um comando verifica tudo)

```bash
git clone https://github.com/inematds/iclaudex.git ~/claudex
cd ~/claudex
bash install.sh
```

O `install.sh` verifica cada prÃ©-requisito, instala o Codex CLI se estiver faltando, aponta para `codex login` se necessÃ¡rio, e roda os testes de validaÃ§Ã£o de plataforma ao final. Pode ser reexecutado a qualquer momento para reconfirmar o setup.

Depois que reportar verde, adicione o plugin ao seu projeto:

```bash
# dentro da raiz do seu projeto, em uma sessÃ£o Claude Code:

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>

cp -r ~/claudex .claude/plugins/claudex
/reload-plugins
```

Ou faÃ§a um symlink para as atualizaÃ§Ãµes ficarem sincronizadas:

```bash
mkdir -p .claude/plugins
ln -s ~/claudex .claude/plugins/claudex
/reload-plugins
```

### Verificar

```bash
/claudex:doctor
```

Roda o diagnÃ³stico de prÃ©-voo dentro do Claude Code. Se algo estiver vermelho, corrija antes de executar um loop real. O mesmo diagnÃ³stico tambÃ©m roda como script shell:

```bash
bash .claude/plugins/claudex/scripts/doctor.sh
```

## Experimente

Em uma sessÃ£o Claude Code dentro de qualquer projeto git:

```
/claudex:plan adicionar um sistema de feature flag a este app
```

Escolha "Me entreviste primeiro" quando solicitado, responda trÃªs perguntas curtas e acompanhe o loop. Claude escreve `PLAN.md`. O Stop hook dispara quando Claude tenta terminar o turno. O hook escreve um script runner que chama o Codex com o prompt de engenheiro sÃªnior da rodada 1. Claude executa o script, lÃª os achados do Codex e revisa o `PLAN.md` (se houver achados relevantes) ou marca o loop como feito.

VocÃª acompanha tudo em uma janela do Claude Code.

## Como funciona (versÃ£o de 60 segundos)

```
USUÃRIO /claudex:plan <tema>
   â†“
O slash command opcionalmente entrevista o usuÃ¡rio, escreve o arquivo de estado, pede ao Claude para escrever PLAN.md
   â†“
Claude escreve PLAN.md, tenta terminar o turno
   â†“
Stop hook dispara â†’ BLOQUEIA com "rode o script runner"
   â†“
Claude roda o runner â†’ Codex retorna achados adversariais (persona da rodada N)
   â†“
Claude lÃª os achados: revisa PLAN.md OU chama mark-done
   â†“
Tenta terminar o turno novamente
   â†“
Stop hook dispara â†’ verifica o sinal:
   - sem-achados-relevantes  â†’ PERMITE, imprime resumo final
   - mÃ¡ximo de rodadas atingido â†’ PERMITE, imprime preocupaÃ§Ãµes restantes
   - senÃ£o                   â†’ incrementa rodada, rotaciona persona, BLOQUEIA com nova rodada
```

O Stop hook Ã© fail-open em todo lugar. Qualquer erro retorna `{"decision":"approve"}` para que o usuÃ¡rio nunca fique preso. Leia [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md) para o detalhamento completo.

## ConfiguraÃ§Ã£o

| VariÃ¡vel | PadrÃ£o | O que faz |
|---|---|---|
| `CLAUDEX_MAX_PLAN_ROUNDS` | 3 | MÃ¡ximo de rodadas do loop de planejamento antes de parar |
| `CLAUDEX_MAX_REVIEW_ROUNDS` | 3 | MÃ¡ximo de rodadas do loop de revisÃ£o (v2) |
| `CLAUDEX_STALE_MINUTES` | 15 | Loops mais antigos que isso sÃ£o limpos automaticamente na prÃ³xima invocaÃ§Ã£o |
| `CLAUDEX_STATE_DIR` | `.claude/claudex` | LocalizaÃ§Ã£o do diretÃ³rio de estado |

## Expectativa de custo

Cada rodada do modo de planejamento Ã© uma revisÃ£o completa do Codex sobre o `PLAN.md`. Na prÃ¡tica isso Ã© ~25â€“30k tokens do Codex por rodada. Com as 3 rodadas padrÃ£o, espere **~75â€“90k tokens por `/claudex:plan`**. O Codex autentica com sua conta ChatGPT, entÃ£o a cobranÃ§a vai para o seu plano ChatGPT Plus / Pro / Team / Enterprise, nÃ£o para o claudex. Se vocÃª tem um rate limit apertado, use `--rounds 2` para temas simples e reserve `--rounds 5+` para designs de alto risco.

## SeguranÃ§a

O plugin Ã© projetado para falhar de forma segura em todo lugar. VocÃª nunca vai ficar preso em um loop quebrado. Veja [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md) para a lista completa do que o claudex faz e NÃƒO faz.

Destaques:

- Hook falha de forma segura em todo erro (ERR trap instalado no topo)
- Modo de planejamento sÃ³ escreve em `PLAN.md` e `.claude/claudex/`
- **Modo de revisÃ£o v1 Ã© somente leitura.** Ele NÃƒO edita seu cÃ³digo
- Loops concorrentes detectados e recusados (baseado em fase, nÃ£o em presenÃ§a de arquivo)
- Loops obsoletos limpos automaticamente apÃ³s 15 min
- Escritas de estado atÃ´micas (tmp + rename)
- TransiÃ§Ãµes de fase CAS previnem race conditions

## DocumentaÃ§Ã£o

- [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md). ExplicaÃ§Ã£o tÃ©cnica completa. Ciclo de vida do loop, mÃ¡quina de estados, padrÃµes fail-open.
- [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md). Garantias e nÃ£o-garantias explÃ­citas. Leia antes de instalar.
- [`docs/V2_DESIGN.md`](plugins/claudex/docs/V2_DESIGN.md). Design para o modo de revisÃ£o com auto-apply v2 (nÃ£o construÃ­do na v1).

## Testes

```bash
# Fase 0: confirma que os comportamentos da plataforma funcionam na sua mÃ¡quina (50 verificaÃ§Ãµes)
bash plugins/claudex/tests/platform-validation.sh

# Smoke test: simula o ciclo de vida completo sem invocar o Codex (60 verificaÃ§Ãµes)
bash plugins/claudex/tests/smoke-test.sh

# E2E sintÃ©tico: chamadas reais ao Codex contra um repositÃ³rio descartÃ¡vel (19 verificaÃ§Ãµes, custa alguns centavos em tokens)
bash plugins/claudex/tests/synthetic-e2e.sh
```

Todos os trÃªs devem passar antes de confiar o claudex em um projeto real.

## Estrutura do projeto

```
claudex/
â”œâ”€â”€ .claude-plugin/marketplace.json   # Manifesto do marketplace
â”œâ”€â”€ plugins/claudex/
â”‚   â”œâ”€â”€ .claude-plugin/plugin.json    # Manifesto do plugin
â”‚   â”œâ”€â”€ commands/
â”‚   â”‚   â”œâ”€â”€ plan.md                   # /claudex:plan (com entrevista)
â”‚   â”‚   â”œâ”€â”€ review.md                 # /claudex:review
â”‚   â”‚   â”œâ”€â”€ status.md                 # /claudex:status
â”‚   â”‚   â”œâ”€â”€ doctor.md                 # /claudex:doctor
â”‚   â”‚   â”œâ”€â”€ cancel.md                 # /claudex:cancel
â”‚   â”‚   â””â”€â”€ rollback.md               # /claudex:rollback
â”‚   â”œâ”€â”€ hooks/
â”‚   â”‚   â”œâ”€â”€ hooks.json                # Registro do Stop hook
â”‚   â”‚   â””â”€â”€ stop-hook.sh              # Motor do ciclo de vida, fail-open em todo lugar
â”‚   â”œâ”€â”€ scripts/
â”‚   â”‚   â”œâ”€â”€ start-loop.sh             # Configura o estado, recusa loops concorrentes
â”‚   â”‚   â”œâ”€â”€ mark-done.sh              # Claude chama isso para sinalizar LGTM
â”‚   â”‚   â”œâ”€â”€ status.sh                 # Implementa /claudex:status
â”‚   â”‚   â”œâ”€â”€ doctor.sh                 # Implementa /claudex:doctor
â”‚   â”‚   â”œâ”€â”€ cancel-loop.sh
â”‚   â”‚   â”œâ”€â”€ rollback-loop.sh
â”‚   â”‚   â”œâ”€â”€ state-helpers.sh          # Escrita atÃ´mica, CAS, sweeper, lockfile
â”‚   â”‚   â”œâ”€â”€ personas.sh               # Personas de revisor por rodada
â”‚   â”‚   â””â”€â”€ prompts/                  # InstruÃ§Ãµes com templates
â”‚   â”œâ”€â”€ tests/
â”‚   â”‚   â”œâ”€â”€ platform-validation.sh
â”‚   â”‚   â”œâ”€â”€ smoke-test.sh
â”‚   â”‚   â””â”€â”€ synthetic-e2e.sh
â”‚   â””â”€â”€ docs/
â””â”€â”€ docs/images/                      # Diagramas do README
```

## ResoluÃ§Ã£o de problemas

**`/claudex` nÃ£o aparece na minha lista de slash commands.**
VocÃª pulou o `/reload-plugins` apÃ³s colocar o plugin, ou a pasta do plugin nÃ£o estÃ¡ onde o Claude Code espera. Confirme que `.claude/plugins/claudex/.claude-plugin/plugin.json` existe. EntÃ£o rode `/reload-plugins`.

**`codex exec` falha com "auth required" ou similar.**
Rode `codex login` em um terminal normal. Ele abre um navegador. Entre com sua conta ChatGPT (Plus ou superior).

**`/claudex:doctor` sinaliza algo em vermelho.**
O doctor nomeia explicitamente a verificaÃ§Ã£o que falhou. As mais comuns: `codex` nÃ£o estÃ¡ no PATH (instale o CLI), diretÃ³rio de estado sem permissÃ£o de escrita (verifique as permissÃµes), arquivo do plugin faltando (clone novamente ou `/reload-plugins`).

**O hook dispara mas o Claude nÃ£o continua o loop.**
Verifique `.claude/claudex/log` em busca de entradas de ERR-trap. Causa mais provÃ¡vel: o script runner imprimiu um erro do Codex CLI. Rode `bash .claude/claudex/<id>-runner.sh` manualmente para ver o que o Codex disse.

**Um loop estÃ¡ travado e `/claudex:cancel` nÃ£o ajudou.**
Use `/claudex:rollback` para apagar todos os arquivos de estado. EntÃ£o inicie um loop novo.

**Quero depurar o que o hook estÃ¡ fazendo.**
Defina `CLAUDEX_VERBOSE=1` no seu ambiente antes de invocar `/claudex`. Os logs serÃ£o mais detalhados em `.claude/claudex/log`.

## LicenÃ§a

MIT. Veja [`LICENSE`](LICENSE).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>