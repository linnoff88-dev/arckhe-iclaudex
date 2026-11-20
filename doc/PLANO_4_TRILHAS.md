# Plano: iClaudex — 4 Trilhas de Uso

**Data:** 2026-04-29
**Foco:** Como USAR o Claudex (não como construir)
**Status:** Aprovado — pronto para execução

---

## Decisões Aprovadas

1. **Remover** `docs/como-construimos-o-claudex.html` do iclaudex (era do projeto `makeclaudex`, não pertence aqui).
2. **Aproveitar** as 9 imagens PNG do `doc/ChatGPT Image 28 de abr. de 2026, 23_47_31/` como base — mover para `docs/images/`.
3. **Complementar** com SVGs inline quando precisar de diagramas técnicos extras.
4. **Exemplos PLAN.md completos** no Módulo 3.6 (não resumidos).
5. **Ordem de execução:** Trilha 1 completa + 1 módulo amostra primeiro, validar com usuário, depois T2/T3/T4.

---

## Visão Geral das 4 Trilhas

| Trilha | Tema | Cor | Módulos | Pergunta que responde |
|--------|------|-----|---------|----------------------|
| T1 | Fundamentos (do zero) | Teal | 5 | "O que é e por que existe?" |
| T2 | Arquitetura (com imagens) | Blue | 7 | "Como funciona por dentro?" |
| T3 | Uso (mão na massa) | Purple | 6 | "Como uso no meu projeto?" |
| T4 | Recursos avançados | Amber | 6 | "Como customizo e domino?" |

**Total:** 24 módulos × 6 tópicos = ~144 tópicos.

---

## TRILHA 1 — Fundamentos (Teal) · 5 módulos · ~30 min

*"O que é e por que existe"* — sem código, conceitual

### Módulo 1.1 — O problema dos planos fracos
1. Por que IA constrói rápido demais
2. Custo do retrabalho
3. Decisões frágeis e premissas quebradas
4. Riscos ignorados
5. O hábito de pular planejamento
6. Sintomas de plano fraco

### Módulo 1.2 — O que é o Claudex
1. Definição em uma frase
2. A dupla Claude + Codex
3. Por que dois modelos
4. O que o Codex faz
5. O que o Claude faz
6. A filosofia central

### Módulo 1.3 — O ciclo em 5 passos *(imagem: ciclo.png)*
1. Rascunho — Claude escreve PLAN.md
2. Avaliação — Codex critica
3. Revisão — Claude integra achados
4. Repetição — N rodadas
5. Plano travado — pronto pra execução
6. Visualizando o ciclo completo

### Módulo 1.4 — Por que Claude + Codex juntos
1. Forças do Claude
2. Forças do Codex
3. A dinâmica adversarial
4. Por que insights bastam (sem código do Codex)
5. Custo vs. valor
6. Analogia da planta da casa

### Módulo 1.5 — Quando usar e quando não usar
1. Sinais de alta incerteza
2. Tarefas que pedem Claudex
3. Tarefas que dispensam
4. Calibrando rodadas (1, 3, 5, 10)
5. Aplicações além de código
6. Regra prática

---

## TRILHA 2 — Arquitetura (Blue) · 7 módulos · ~70 min

*"Como funciona por dentro"* — uma imagem hero por módulo + SVGs complementares

### Módulo 2.1 — O Stop Hook *(imagem: stop-hook.png)*
1. O que é o Stop Hook
2. ALLOW vs BLOCK
3. Por que hook é necessário
4. O que ele evita
5. Como dispara ao final do turno
6. O hook como motor invisível

### Módulo 2.2 — O Arquivo de Estado YAML *(imagem: yaml-state.png)*
1. Memória entre turnos
2. Campos: mode, phase, round
3. max_rounds e topic
4. decision_signal
5. Onde fica salvo (.claude/claudex/)
6. Por que YAML

### Módulo 2.3 — O Runner Script *(imagem: runner.png)*
1. Função do runner
2. O prompt enviado ao Codex
3. Streaming no terminal
4. Geração dos findings.md
5. Auditabilidade
6. O orquestrador invisível

### Módulo 2.4 — As Três Personas *(imagem: 3-personas.png)*
1. Por que rotação de personas
2. R1 — Engenheiro Sênior
3. R2 — Segurança
4. R3 — Ops/SRE
5. Quando ir além de 3 rodadas
6. Por que essas 3 e não outras

### Módulo 2.5 — A Fase de Sumarização *(imagem: sumarizacao.png)*
1. O problema do silêncio
2. Sem sumarização
3. Com sumarização
4. O que é exibido
5. Por que dar clareza
6. Confiança vs. dúvida

### Módulo 2.6 — O Ciclo Completo Passo a Passo *(imagem: ciclo-completo.png)*
1. Passo 1 — Claude termina o turno
2. Passo 2 — Hook dispara
3. Passo 3 — Atualiza estado
4. Passo 4 — BLOCK com instruções
5. Passo 5 — Runner executa
6. Passo 6 — Claude revisa e retorna ao 2

### Módulo 2.7 — As Seis Camadas de Segurança *(imagem: 6-camadas.png)*
1. Fail-open
2. Escritas atômicas (TMP + RENAME)
3. CAS de fase
4. Lockfile + PID liveness
5. Varredor de loops estagnados (15 min)
6. Validação de CWD

---

## TRILHA 3 — Uso (Purple) · 6 módulos · ~60 min

*"Mão na massa"* — instalação, comandos, exemplos reais e completos

### Módulo 3.1 — Instalação Passo a Passo
1. Pré-requisitos (Claude Code, Codex)
2. Verificação do ambiente
3. Instalação do plugin
4. Primeira configuração
5. `/claudex:doctor` — diagnóstico
6. Troubleshooting comum

### Módulo 3.2 — O comando `/claudex plan`
1. Sintaxe básica
2. Exemplo simples
3. Exemplo com tópico longo
4. Saída esperada
5. O que vai pra PLAN.md
6. Encerrando bem o turno

### Módulo 3.3 — Calibrando rodadas
1. Sintaxe `-N`
2. 1 rodada (rápido)
3. 3 rodadas (padrão)
4. 5 rodadas (complexo)
5. 10 rodadas (exagero)
6. Custo em tokens

### Módulo 3.4 — Os outros comandos
1. `/review` — auditar sem alterar
2. `/cancel` — freio de emergência
3. `/restart` — reiniciar ciclo
4. `/rollback` — limpeza pesada
5. `/status` — ver fase atual
6. `/doctor` — diagnóstico

### Módulo 3.5 — Usando arquivos de escopo
1. Sintaxe `@arquivo`
2. Exemplo com `@scope.md`
3. Exemplo com `@architecture.md`
4. Múltiplos arquivos
5. Por que melhora o plano
6. Quando usar e quando não

### Módulo 3.6 — Exemplos reais ponta-a-ponta
1. Caso 1: Expiração de links curtos
2. Caso 2: Tracking de sessões
3. Caso 3: Migração de auth
4. PLAN.md inicial vs. final (lado a lado, COMPLETOS)
5. findings reais por rodada
6. O que o Codex pegou que o Claude perdeu

---

## TRILHA 4 — Recursos Avançados (Amber) · 6 módulos · ~50 min

*"Maestria"* — domínio profundo + extensões

### Módulo 4.1 — `/claudex review` para planos existentes
1. Diferença vs. plan
2. Quando usar
3. Sintaxe com `@PLAN.md`
4. Auditando sem alterar
5. Custo menor
6. Casos de uso

### Módulo 4.2 — Aplicações além de código
1. Apresentações
2. Documentos estratégicos
3. Propostas comerciais
4. Especificações de produto
5. Roteiros
6. Processos internos

### Módulo 4.3 — Customização de personas
1. Por que customizar
2. Personas para UX
3. Personas para Data
4. Personas para Mobile
5. Trocando a ordem
6. Combinando personas

### Módulo 4.4 — Lendo o estado e debugando
1. Onde fica o `.claude/claudex/`
2. Lendo o YAML manualmente
3. Findings raw
4. Quando o lockfile fica preso
5. Forçando rollback
6. `/doctor` interpretado

### Módulo 4.5 — Métricas e ROI
1. Achados por rodada
2. Custo em tokens
3. Tempo médio de ciclo
4. Comparação com/sem Claudex
5. Quando para de valer
6. Sinais de overuse

### Módulo 4.6 — Quando o Claudex não basta
1. Limitações do modelo
2. Riscos não detectáveis
3. O papel do humano
4. Combinando com revisão de código
5. Limites de rodadas
6. A filosofia final

---

## Mapeamento das 9 Imagens

| # | Arquivo origem | Destino | Onde aparece |
|---|----------------|---------|--------------|
| 1 | `21_12_55.png` | `images/capa.png` | `index.html` (landing) |
| 2 | `23_46_58.png` | `images/ciclo.png` | T1 M1.3 hero |
| 3 | `23_47_04.png` | `images/stop-hook.png` | T2 M2.1 hero |
| 4 | `23_47_14.png` | `images/yaml-state.png` | T2 M2.2 hero |
| 5 | `23_47_20.png` | `images/runner.png` | T2 M2.3 hero |
| 6 | `23_47_26.png` | `images/ciclo-completo.png` | T2 M2.6 hero |
| 7 | `23_47_31.png` | `images/3-personas.png` | T2 M2.4 hero |
| 8 | `23_47_37.png` | `images/sumarizacao.png` | T2 M2.5 hero |
| 9 | `23_47_44.png` | `images/6-camadas.png` | T2 M2.7 hero |

---

## Estrutura Final de Arquivos

```
docs/
├── index.html                       # landing das 4 trilhas (capa.png)
├── images/                          # 9 PNGs movidos do doc/
│   ├── capa.png
│   ├── ciclo.png
│   ├── stop-hook.png
│   ├── yaml-state.png
│   ├── runner.png
│   ├── ciclo-completo.png
│   ├── 3-personas.png
│   ├── sumarizacao.png
│   └── 6-camadas.png
├── trilha1-fundamentos/
│   ├── index.html
│   ├── modulo-1-1.html
│   ├── modulo-1-2.html
│   ├── modulo-1-3.html
│   ├── modulo-1-4.html
│   └── modulo-1-5.html
├── trilha2-arquitetura/
│   ├── index.html
│   └── modulo-2-1.html ... 2-7.html
├── trilha3-uso/
│   ├── index.html
│   └── modulo-3-1.html ... 3-6.html
└── trilha4-avancado/
    ├── index.html
    └── modulo-4-1.html ... 4-6.html
```

---

## Padrões INEMA.CLUB a Seguir

- Botões à ESQUERDA (`justify-start`)
- Números em círculo nos tópicos (não setas)
- 3 seções por tópico: "O que é / Por que aprender / Conceitos-chave"
- Link INEMA.CLUB em todas as páginas (`text-sky-400`)
- Light mode CSS completo (base + cores acento + sem gradiente + especiais + nav)
- Título do módulo com `text-2xl font-bold`
- Theme toggle funcionando
- Mínimo 6 tópicos por módulo
- Botão "Ver Completo" em cada card de módulo no index da trilha

---

## Cores das Trilhas

| Trilha | Cor | Classes Tailwind |
|--------|-----|-----------------|
| T1 | Teal | `text-teal-400`, `bg-teal-500/20`, `border-teal-500/30`, `from-teal-900/30` |
| T2 | Blue | `text-blue-400`, `bg-blue-500/20`, `border-blue-500/30`, `from-blue-900/30` |
| T3 | Purple | `text-purple-400`, `bg-purple-500/20`, `border-purple-500/30`, `from-purple-900/30` |
| T4 | Amber | `text-amber-400`, `bg-amber-500/20`, `border-amber-500/30`, `from-amber-900/30` |

---

## Fonte de Conteúdo Principal

`doc/claudex_conteudo_completo.md` — 37 seções cobrindo conceito, ciclo, comandos, arquitetura, personas, segurança, exemplos. Base autoritativa para todo o conteúdo.

`docs/curso-claudex.html` — versão atual em 3 módulos. Aproveitável como base para T1 (M1, M3.1, M3.2) e T2 (M2.x).

---

## Próximos Passos

1. Mover `doc/ChatGPT Image .../*.png` → `docs/images/` com nomes amigáveis
2. Remover `docs/como-construimos-o-claudex.html` (não pertence ao iclaudex)
3. Construir Trilha 1 completa (5 módulos + index) como amostra
4. Validar com usuário
5. Construir T2 (com imagens), T3 (com PLAN.md completos) e T4
6. Atualizar `docs/index.html` como landing das 4 trilhas
