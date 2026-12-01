ï»¿<h1 align="center">claudex</h1>

<p align="center">
  <strong>Duas IAs discutem o seu plano para vocêÂª nêÂ£o precisar fazer isso.</strong><br/>
  Claude transforma sua ideia em um plano detalhado. Codex (outra IA) critica esse plano de trêÂªs êÂ¢ngulos diferentes. Claude revisa. Eles continuam atêÂ© nêÂ£o restar nada para corrigir. VocêÂª acompanha tudo em uma êÂºnica janela de terminal.
</p>

<p align="center">
  <img src="docs/images/hero-claudex.png" alt="Claudex ê¢â¬â planejamento inteligente com Claude + Codex" width="560"/>
</p>

<p align="center">
  <img src="docs/images/loop_lifecycle.jpg" alt="O ciclo do claudex. Rascunho, CrêÂ­tica, RevisêÂ£o, Pronto." width="820"/>
</p>

<p align="center">
  <a href="https://github.com/linnoff88-dev/iclaudex"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="https://github.com/linnoff88-dev/arckhe-iclaudex/blob/main/LICENSE"><img src="https://img.shields.io/badge/LicenêÂ§a-MIT-3DA639?style=for-the-badge" alt="MIT"/></a>
</p>

---

## O que vocêÂª recebe

- **Um plano que jêÂ¡ foi contestado.** VocêÂª comeêÂ§a com uma linha. VocêÂª termina com um plano numerado que sobreviveu a rodadas de questionamento cruzado.
- **Duas IAs se verificando mutuamente.** Claude êÂ© o escritor. Codex êÂ© o revisor. Nenhum dos dois tem a êÂºltima palavra sozinho.
- **TrêÂªs chapêÂ©us de revisor diferentes.** Rodada 1 pensa como um engenheiro sêÂªnior. Rodada 2 pensa como um especialista em seguranêÂ§a. Rodada 3 pensa como alguêÂ©m de ops. Assim vocêÂª nêÂ£o deixa escapar nenhuma categoria de problema.
- **Uma janela, sem babysitting.** VocêÂª digita um slash command. Vai embora. Volta para um plano pronto e um resumo limpo do que mudou em cada rodada.

## Para quem êÂ©

O Claudex êÂ© uma ferramenta de desenvolvedor. VocêÂª vai se sentir confortêÂ¡vel se:

- JêÂ¡ usa o **Claude Code** (o CLI oficial da Anthropic).
- EstêÂ¡ disposto a rodar alguns comandos de terminal para instalar as dependêÂªncias.
- Tem uma conta **ChatGPT Plus, Pro, Team ou Enterprise** (o Codex autentica com isso).

---

## Como parece na prêÂ¡tica

```
$ /claudex:plan adicionar datas de expiraêÂ§êÂ£o aos meus links

  Quer que eu faêÂ§a perguntas para afinar o tema, ou pode comeêÂ§ar?
    ê¢â â Me entreviste primeiro
    ê¢â â Iniciar o loop agora

  Rodada 1 de 3, RevisêÂ£o de engenheiro sêÂªnior
        Codex: 5 achados (2 alto, 3 mêÂ©dio)
  Rodada 2 de 3, RevisêÂ£o de seguranêÂ§a e integridade de dados
        Codex: 1 alto, 1 baixo
  Rodada 3 de 3, RevisêÂ£o de Ops e SRE
        Codex: nenhum achado substantivo
  LGTM. Plano bloqueado.

  Plano: PLAN.md
  Log:  .claude/claudex/<id>.log
```

VocêÂª digitou um comando. Assistiu trêÂªs personas diferentes questionarem o plano de trêÂªs êÂ¢ngulos atêÂ© nêÂ£o sobrar nada para questionar. Saiu com um plano validado. NêÂ£o tocou no teclado entre o primeiro comando e a saêÂ­da final.

Isso êÂ© o claudex.

---

## Por baixo do capêÂ´

Dois slash commands ligados por um Stop hook do Claude Code, mais quatro comandos utilitêÂ¡rios. O Stop hook êÂ© o êÂºnico mecanismo no Claude Code capaz de forêÂ§ar um loop autêÂ´nomo. O Claudex o usa para manter Claude e Codex em diêÂ¡logo atêÂ© o trabalho estar pronto.

| Comando | Modo | Comportamento |
|---|---|---|
| `/claudex:plan [flags] <feature>` | Modo de planejamento | Opcionalmente entrevista vocêÂª para afinar o tema, entêÂ£o Claude escreve `PLAN.md`, Codex pressiona de forma adversarial, Claude revisa. Cada rodada usa uma persona de revisor diferente. Repete atêÂ© LGTM ou N rodadas. |
| `/claudex:review` | Modo de revisêÂ£o | Codex revisa o diff. Achados e correêÂ§êÂµes propostas sêÂ£o escritos em `reviews/`. **Somente leitura na v1.** |
| `/claudex:status` | utilitêÂ¡rio | Imprime o modo, fase, rodada, tempo decorrido e contagem de severidade por rodada do loop atual. Somente leitura. |
| `/claudex:doctor` | utilitêÂ¡rio | DiagnêÂ³stico de prêÂ©-voo. Verifica bash, Codex CLI, integridade dos arquivos do plugin, hook fail-open. Rode apêÂ³s a instalaêÂ§êÂ£o. |
| `/claudex:cancel` | utilitêÂ¡rio | Cancela o loop ativo de forma segura. |
| `/claudex:rollback` | utilitêÂ¡rio | Limpeza nuclear de todos os arquivos de estado. |

### Flags do modo de planejamento

| Flag | Efeito |
|---|---|
| `--rounds N` | Substitui o nêÂºmero mêÂ¡ximo de rodadas (padrêÂ£o: 3). OpêÂ§êÂµes comuns: 3 (padrêÂ£o, rêÂ¡pido), 5 (mais aprofundado), 7+ (alto risco). |
| `--from-draft` | Usa o `PLAN.md` existente na raiz do projeto em vez de criar um do zero. O arquivo deve existir e nêÂ£o estar vazio. |
| `--skip-interview` | Pula a oferta de entrevista e inicia o loop imediatamente. |

### Exemplos

```
/claudex:plan adicionar datas de expiraêÂ§êÂ£o aos meus links               # 3 rodadas padrêÂ£o, entrevista oferecida
/claudex:plan --rounds 5 migrar auth para Clerk                         # 5 rodadas, mais aprofundado
/claudex:plan --from-draft refatorar o pipeline de cobranêÂ§a             # usa o PLAN.md existente
/claudex:plan --skip-interview --rounds 3 corrigir o bug de auth        # pula a entrevista
```

## Por que êÂ© diferente de Claude solo ou Codex solo

A maioria dos plugins de "loop de IA" para o Claude Code sêÂ³ faz revisêÂ£o de cêÂ³digo. O modo de planejamento êÂ© o desbloqueio maior. Ter o Codex pressionando um *design* antes de vocêÂª escrever uma linha de cêÂ³digo êÂ© o movimento que mais rende ao longo do tempo. Duas rodadas e seu plano estêÂ¡ blindado. VocêÂª nêÂ£o escreveu nenhum cêÂ³digo. Essa êÂ© a mêÂ¡gica.

E as rodadas nêÂ£o sêÂ£o idêÂªnticas. Cada rodada coloca o Codex em um revisor diferente:

![TrêÂªs revisores, um loop. Engenheiro sêÂªnior, seguranêÂ§a, ops/SRE.](docs/images/persona_rotation.jpg)

- **Rodada 1, o engenheiro sêÂªnior.** CaêÂ§a falhas de design e suposiêÂ§êÂµes quebradas.
- **Rodada 2, o revisor de seguranêÂ§a e integridade de dados.** Lacunas de auth, race conditions, recuperaêÂ§êÂ£o de falhas parciais, perda de dados.
- **Rodada 3+, o revisor de ops e SRE.** SeguranêÂ§a de rollback, observabilidade, rollout gradual, versêÂµes concorrentes.

Se `--rounds N` ultrapassar trêÂªs, a persona de ops aprofunda nas rodadas seguintes em vez de se tornar genêÂ©rica.

## PrêÂ©-requisitos

Antes de instalar o claudex, vocêÂª precisa:

| Requisito | Por quêÂª | Como obter |
|---|---|---|
| **Claude Code** | Onde o claudex roda | https://docs.claude.com/en/docs/claude-code |
| **Node.js 18.18+** | O Codex CLI êÂ© um app Node | https://nodejs.org/ ou use `nvm` |
| **Codex CLI** | claudex chama `codex exec` diretamente | `npm install -g @openai/codex` |
| **ChatGPT Plus ou superior** | Codex autentica com sua conta ChatGPT | https://chatgpt.com/ |
| **Bash** | Hooks e scripts sêÂ£o bash | Nativo no macOS e Linux. Windows precisa do WSL. |
| **`codex login`** | Autentica o Codex CLI | Rode `codex login` apêÂ³s a instalaêÂ§êÂ£o (abre um navegador) |

### Companheiro recomendado (nêÂ£o obrigatêÂ³rio)

[`openai/codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) êÂ© o plugin oficial do Codex para Claude Code. Adiciona os slash commands `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` e `/codex:setup`.

Para instalar:

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/reload-plugins
/codex:setup
```

O claudex funciona sem ele (invocamos o CLI `codex` diretamente), mas usar os dois juntos êÂ© a experiêÂªncia completa.

## InstalaêÂ§êÂ£o

### Caminho rêÂ¡pido (um comando verifica tudo)

```bash
git clone https://github.com/linnoff88-dev/iclaudex.git ~/claudex
cd ~/claudex
bash install.sh
```

O `install.sh` verifica cada prêÂ©-requisito, instala o Codex CLI se estiver faltando, aponta para `codex login` se necessêÂ¡rio, e roda os testes de validaêÂ§êÂ£o de plataforma ao final. Pode ser reexecutado a qualquer momento para reconfirmar o setup.

Depois que reportar verde, adicione o plugin ao seu projeto:

```bash
# dentro da raiz do seu projeto, em uma sessêÂ£o Claude Code:

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>

cp -r ~/claudex .claude/plugins/claudex
/reload-plugins
```

Ou faêÂ§a um symlink para as atualizaêÂ§êÂµes ficarem sincronizadas:

```bash
mkdir -p .claude/plugins
ln -s ~/claudex .claude/plugins/claudex
/reload-plugins
```

### Verificar

```bash
/claudex:doctor
```

Roda o diagnêÂ³stico de prêÂ©-voo dentro do Claude Code. Se algo estiver vermelho, corrija antes de executar um loop real. O mesmo diagnêÂ³stico tambêÂ©m roda como script shell:

```bash
bash .claude/plugins/claudex/scripts/doctor.sh
```

## Experimente

Em uma sessêÂ£o Claude Code dentro de qualquer projeto git:

```
/claudex:plan adicionar um sistema de feature flag a este app
```

Escolha "Me entreviste primeiro" quando solicitado, responda trêÂªs perguntas curtas e acompanhe o loop. Claude escreve `PLAN.md`. O Stop hook dispara quando Claude tenta terminar o turno. O hook escreve um script runner que chama o Codex com o prompt de engenheiro sêÂªnior da rodada 1. Claude executa o script, lêÂª os achados do Codex e revisa o `PLAN.md` (se houver achados relevantes) ou marca o loop como feito.

VocêÂª acompanha tudo em uma janela do Claude Code.

## Como funciona (versêÂ£o de 60 segundos)

```
USUêÂRIO /claudex:plan <tema>
   ê¢â â
O slash command opcionalmente entrevista o usuêÂ¡rio, escreve o arquivo de estado, pede ao Claude para escrever PLAN.md
   ê¢â â
Claude escreve PLAN.md, tenta terminar o turno
   ê¢â â
Stop hook dispara ê¢â â BLOQUEIA com "rode o script runner"
   ê¢â â
Claude roda o runner ê¢â â Codex retorna achados adversariais (persona da rodada N)
   ê¢â â
Claude lêÂª os achados: revisa PLAN.md OU chama mark-done
   ê¢â â
Tenta terminar o turno novamente
   ê¢â â
Stop hook dispara ê¢â â verifica o sinal:
   - sem-achados-relevantes  ê¢â â PERMITE, imprime resumo final
   - mêÂ¡ximo de rodadas atingido ê¢â â PERMITE, imprime preocupaêÂ§êÂµes restantes
   - senêÂ£o                   ê¢â â incrementa rodada, rotaciona persona, BLOQUEIA com nova rodada
```

O Stop hook êÂ© fail-open em todo lugar. Qualquer erro retorna `{"decision":"approve"}` para que o usuêÂ¡rio nunca fique preso. Leia [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md) para o detalhamento completo.

## ConfiguraêÂ§êÂ£o

| VariêÂ¡vel | PadrêÂ£o | O que faz |
|---|---|---|
| `CLAUDEX_MAX_PLAN_ROUNDS` | 3 | MêÂ¡ximo de rodadas do loop de planejamento antes de parar |
| `CLAUDEX_MAX_REVIEW_ROUNDS` | 3 | MêÂ¡ximo de rodadas do loop de revisêÂ£o (v2) |
| `CLAUDEX_STALE_MINUTES` | 15 | Loops mais antigos que isso sêÂ£o limpos automaticamente na prêÂ³xima invocaêÂ§êÂ£o |
| `CLAUDEX_STATE_DIR` | `.claude/claudex` | LocalizaêÂ§êÂ£o do diretêÂ³rio de estado |

## Expectativa de custo

Cada rodada do modo de planejamento êÂ© uma revisêÂ£o completa do Codex sobre o `PLAN.md`. Na prêÂ¡tica isso êÂ© ~25ê¢â¬â30k tokens do Codex por rodada. Com as 3 rodadas padrêÂ£o, espere **~75ê¢â¬â90k tokens por `/claudex:plan`**. O Codex autentica com sua conta ChatGPT, entêÂ£o a cobranêÂ§a vai para o seu plano ChatGPT Plus / Pro / Team / Enterprise, nêÂ£o para o claudex. Se vocêÂª tem um rate limit apertado, use `--rounds 2` para temas simples e reserve `--rounds 5+` para designs de alto risco.

## SeguranêÂ§a

O plugin êÂ© projetado para falhar de forma segura em todo lugar. VocêÂª nunca vai ficar preso em um loop quebrado. Veja [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md) para a lista completa do que o claudex faz e NêÆO faz.

Destaques:

- Hook falha de forma segura em todo erro (ERR trap instalado no topo)
- Modo de planejamento sêÂ³ escreve em `PLAN.md` e `.claude/claudex/`
- **Modo de revisêÂ£o v1 êÂ© somente leitura.** Ele NêÆO edita seu cêÂ³digo
- Loops concorrentes detectados e recusados (baseado em fase, nêÂ£o em presenêÂ§a de arquivo)
- Loops obsoletos limpos automaticamente apêÂ³s 15 min
- Escritas de estado atêÂ´micas (tmp + rename)
- TransiêÂ§êÂµes de fase CAS previnem race conditions

## DocumentaêÂ§êÂ£o

- [`docs/ARCHITECTURE.md`](plugins/claudex/docs/ARCHITECTURE.md). ExplicaêÂ§êÂ£o têÂ©cnica completa. Ciclo de vida do loop, mêÂ¡quina de estados, padrêÂµes fail-open.
- [`docs/SAFETY.md`](plugins/claudex/docs/SAFETY.md). Garantias e nêÂ£o-garantias explêÂ­citas. Leia antes de instalar.
- [`docs/V2_DESIGN.md`](plugins/claudex/docs/V2_DESIGN.md). Design para o modo de revisêÂ£o com auto-apply v2 (nêÂ£o construêÂ­do na v1).

## Testes

```bash
# Fase 0: confirma que os comportamentos da plataforma funcionam na sua mêÂ¡quina (50 verificaêÂ§êÂµes)
bash plugins/claudex/tests/platform-validation.sh

# Smoke test: simula o ciclo de vida completo sem invocar o Codex (60 verificaêÂ§êÂµes)
bash plugins/claudex/tests/smoke-test.sh

# E2E sintêÂ©tico: chamadas reais ao Codex contra um repositêÂ³rio descartêÂ¡vel (19 verificaêÂ§êÂµes, custa alguns centavos em tokens)
bash plugins/claudex/tests/synthetic-e2e.sh
```

Todos os trêÂªs devem passar antes de confiar o claudex em um projeto real.

## Estrutura do projeto

```
claudex/
ê¢âÅê¢ââ¬ê¢ââ¬ .claude-plugin/marketplace.json   # Manifesto do marketplace
ê¢âÅê¢ââ¬ê¢ââ¬ plugins/claudex/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ .claude-plugin/plugin.json    # Manifesto do plugin
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ commands/
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ plan.md                   # /claudex:plan (com entrevista)
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ review.md                 # /claudex:review
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ status.md                 # /claudex:status
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ doctor.md                 # /claudex:doctor
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ cancel.md                 # /claudex:cancel
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ rollback.md               # /claudex:rollback
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ hooks/
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ hooks.json                # Registro do Stop hook
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ stop-hook.sh              # Motor do ciclo de vida, fail-open em todo lugar
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ scripts/
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ start-loop.sh             # Configura o estado, recusa loops concorrentes
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ mark-done.sh              # Claude chama isso para sinalizar LGTM
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ status.sh                 # Implementa /claudex:status
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ doctor.sh                 # Implementa /claudex:doctor
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ cancel-loop.sh
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ rollback-loop.sh
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ state-helpers.sh          # Escrita atêÂ´mica, CAS, sweeper, lockfile
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ personas.sh               # Personas de revisor por rodada
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ prompts/                  # InstruêÂ§êÂµes com templates
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ tests/
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ platform-validation.sh
ê¢ââ   ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ smoke-test.sh
ê¢ââ   ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ synthetic-e2e.sh
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ docs/
ê¢ââê¢ââ¬ê¢ââ¬ docs/images/                      # Diagramas do README
```

## ResoluêÂ§êÂ£o de problemas

**`/claudex` nêÂ£o aparece na minha lista de slash commands.**
VocêÂª pulou o `/reload-plugins` apêÂ³s colocar o plugin, ou a pasta do plugin nêÂ£o estêÂ¡ onde o Claude Code espera. Confirme que `.claude/plugins/claudex/.claude-plugin/plugin.json` existe. EntêÂ£o rode `/reload-plugins`.

**`codex exec` falha com "auth required" ou similar.**
Rode `codex login` em um terminal normal. Ele abre um navegador. Entre com sua conta ChatGPT (Plus ou superior).

**`/claudex:doctor` sinaliza algo em vermelho.**
O doctor nomeia explicitamente a verificaêÂ§êÂ£o que falhou. As mais comuns: `codex` nêÂ£o estêÂ¡ no PATH (instale o CLI), diretêÂ³rio de estado sem permissêÂ£o de escrita (verifique as permissêÂµes), arquivo do plugin faltando (clone novamente ou `/reload-plugins`).

**O hook dispara mas o Claude nêÂ£o continua o loop.**
Verifique `.claude/claudex/log` em busca de entradas de ERR-trap. Causa mais provêÂ¡vel: o script runner imprimiu um erro do Codex CLI. Rode `bash .claude/claudex/<id>-runner.sh` manualmente para ver o que o Codex disse.

**Um loop estêÂ¡ travado e `/claudex:cancel` nêÂ£o ajudou.**
Use `/claudex:rollback` para apagar todos os arquivos de estado. EntêÂ£o inicie um loop novo.

**Quero depurar o que o hook estêÂ¡ fazendo.**
Defina `CLAUDEX_VERBOSE=1` no seu ambiente antes de invocar `/claudex`. Os logs serêÂ£o mais detalhados em `.claude/claudex/log`.

## LicenêÂ§a

MIT. Veja [`LICENSE`](LICENSE).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>