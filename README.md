# cd-moj — Repositório do JUIZ

Código que roda **nas máquinas de julgamento** (sem server/web). Uma máquina de juiz clona
**só este repo + o `mojtools`** (sandbox) e sobe o **agente** (`moj-agent`), que conecta na API
do MOJ, **puxa jobs no heartbeat** (modelo pull) e **baixa o pacote de cada problema sob demanda
p/ um cache local** — sem clonar repo, sem NFS. Na 1ª vez calibra o problema e **reporta o TL**.

## Os dois repos que um juiz precisa

| Repo | Caminho (dev) | O que é |
|---|---|---|
| **judge** (este, `cdjudge`) | `~/judge` | Agente pull (`agent/`) + `install.sh`/`Makefile` + o unit systemd. |
| **mojtools** (`mojtools`) | `~/mojtools` | Sandbox/julgamento: `build-and-test.sh`, `cage-run.sh`, `calibreitor.sh`, `lang/`, o rootfs. |

> Repos git independentes. O **cdmoj** (server/web) **não** é clonado no juiz — o agente só faz
> `curl` de SAÍDA p/ a API (`MOJ_API`). Problemas: baixados por problema (`GET /judge/package`) p/
> o `JUDGE_CACHE` (default `~/.cache/moj/problems`), nunca versionados.

## Instalação (recomendado: `install.sh`)

O `install.sh` detecta a distro, confere/instala as dependências, monta o **rootfs** da jaula,
escreve o `etc/agent.env` + o token, e sobe o agente. Idempotente.

```bash
git clone <cdjudge>   ~/judge        # TEM de ser $HOME/judge (o unit usa %h/judge)
git clone <mojtools>  ~/mojtools
sudo loginctl enable-linger "$USER"  # OBRIGATÓRIO — ver abaixo
cd ~/judge
make doctor                                   # só confere (deps + bwrap real + rootfs)
make install CAP=pos MOJ_API=https://moj.naquadah.com.br/api/v1 \
     INSTALL_FLAGS="--token /caminho/worker.token"
# capability: pos | gpu | cm | hu  (uma instância por capacidade)
```

Outras flags do `install.sh` que o `make` não expõe (passe por `INSTALL_FLAGS`): **`--yes`**
(não pergunta nada — é o que torna a instalação scriptável), **`--check`** (só roda o doctor e
**não escreve nada**; é o que o `make doctor` usa), **`--partition off|numa|cpus:N`** e
**`--reserve N`** (já instala a máquina particionada, sem precisar editar o `agent.env` depois) e
**`--cache <dir>`** (move o cache de pacotes p/ um disco com espaço).

> **Linger é obrigatório** (com `--systemd user`, o default): sem ele o user manager morre no
> logout — o agente cai junto **e**, pior, o limite **duro** de memória da jaula some (ele vem de
> `systemd-run --user --scope -p MemoryMax`, que precisa do user manager; sem isso sobra só o "MLE
> por RSS medido depois", que não contém um estouro rápido).
>
> **Rodar como root NÃO é alternativa:** como root o `cage-run.sh` usa cgroup **v1** (`cset`), que
> não existe em distro moderna (cgroup v2 unificado) ⇒ **nenhum** limite de memória. O agente é p/
> rodar como **usuário comum**.
>
> **Ubuntu ≥ 24.04:** o AppArmor bloqueia user-namespace de processo não-root
> (`kernel.apparmor_restrict_unprivileged_userns=1`) e **sem userns não há `bwrap`**. Numa máquina
> dedicada a julgar, libere:
> `echo 'kernel.apparmor_restrict_unprivileged_userns=0' | sudo tee /etc/sysctl.d/99-moj-judge.conf && sudo sysctl --system`.
> O `make doctor` acusa isso e imprime o remédio.

O **rootfs** é o **PADRÃO** (não opcional): os compiladores moram numa raiz reprodutível
(`$HOME/moj-sysroot`), então o host só precisa do runtime (`bwrap`, coreutils, …). Modos
(`--sysroot`):

| modo | como | quando |
|---|---|---|
| `pull` (default) | `podman pull ghcr.io/cd-moj/moj-sysroot` + export | máquina com podman |
| `tar` | extrai um tarball (`make sysroot-tar TAR=…`) | **C3SL / sem podman / sem root** |
| `build` | `mojtools/make-sysroot.sh` (precisa podman) | montar do zero |
| `keep` | usa o que já está em `--sysroot-dir` | a rootfs veio de fora (ex.: **root** a construiu) |
| `host` | usa o host (`CAGE_ROOT=host`) | todos os compiladores já no host |

**APL (Dyalog):** o `.deb` é proprietário e não vai em imagem pública — instale-o na rootfs com
`--sysroot build --apl /caminho/dyalog.deb` (camada extra; o `postinst` cria `/usr/bin/dyalogscript`).

**Camadas extras da rootfs** (toolchains grandes/locais que não vão na imagem — planners PDDL/SAT,
solvers do curso de compiladores, …): o lugar PADRÃO na máquina de juiz é **`~/rootfs-extras/`**
(ex.: `/home/moj/rootfs-extras/planners`). Provisionado por rsync (não é git, não entra na imagem);
o `lang/<lang>/prep.sh` binda o que precisar na jaula (`-b <dir>`, o mesmo padrão do `/opt/kotlin`).

**Se o userns só foi liberado p/ o `bwrap`** (perfil AppArmor, em vez do sysctl global), o `podman`
**rootless** do usuário do agente também fica sem namespace ⇒ construa a rootfs **como root**
(`sudo bash ../mojtools/make-sysroot.sh --out ~agente/moj-sysroot --apl …`, depois `chown -R`) e
instale com **`--sysroot keep`**.

> **`make config`/`make sysroot` agora PRESERVAM o `agent.env` existente**: flag explícita vence;
> sem flag, vale o valor que JÁ está no arquivo (só então o default) — e linhas extras
> (`MOJ_RESOLVE`, `AGENT_CACHE_*`, …) são mantidas. (Antes reescreviam com defaults — `MOJ_API`
> voltava p/ localhost e `AGENT_PARTITION`/`AGENT_RESERVE` sumiam; foi a divergência de config
> que wedgeou o restart no incidente 2026-07-15.) Além disso a config de partição **aplicada**
> persiste em `<cache>/../agent-state.json` e é a fonte da verdade do boot — servidor > estado
> persistido > agent.env.
>
> ⚠️ `--systemd system` **não funciona**: o unit é *user* (usa `%h`), e copiado p/
> `/etc/systemd/system/` procuraria o config em `/root/judge/…`. Use `user` (default) ou `none`.

### Dependências (o doctor confere)

Host, sempre: `bash bubblewrap /usr/bin/time coreutils util-linux(taskset,flock,getopt) bc make
diffutils gawk grep sed tar gzip curl jq git procps`. Opcionais: `podman`+`unzip` (montar rootfs),
`wget` (lang/riscv), `g++` (bridges do testlib/interativo), `cset` (root), `nvidia-smi`/`rocm-smi`
(capability `gpu`). Em modo `host`, some a lista inteira de compiladores (ver `mojtools/check-deps.sh`).

### Token de worker (segredo)

A API valida `Authorization: Bearer mojw_<segredo>` contra um token **compartilhado** (600):

```bash
# no host da API, uma vez:
TOK="mojw_$(head -c 24 /dev/urandom | base64 | tr -dc 'A-Za-z0-9')"
install -Dm600 <(printf '%s' "$TOK") "$RUNDIR/secrets/worker.token"
# no juiz: --token <arquivo>  (ou instale à mão em ~/judge/etc/worker.token, 600)
```

## Subir/reiniciar o agente — SEM PERDER FILA

Reiniciar é sempre seguro: os jobs em voo morrem **limpos** (a árvore inteira, sem órfãos) e o
servidor os **re-enfileira NA HORA** quando o agente novo registra com `boot:true` — nenhuma
submissão/calibração se perde (rede de segurança: `q_reconcile` 120s / `upd_reconcile` 1800s
p/ host morto). A config de partição volta exatamente como estava (`agent-state.json` + a config
do servidor adotada no boot) — restart nunca mais wedgeia por config divergente.

- **`moj judges restart <host>`** (admin, sem SSH) — o agente mata os slots (SIGKILL no grupo de
  processos de cada job, reportando judge-error/calib-fail ao servidor) e se re-executa.
  `moj judges reset <host>` só mata os jobs presos e reconcilia a config, sem reiniciar o processo.
- **systemd (user)** — o `install.sh` já faz `enable --now`. Manual:
  `systemctl --user restart moj-agent@pos` · `journalctl --user -u moj-agent@pos -f`.
  O unit vive aqui: `etc/systemd/moj-agent@.service` (user unit, paths `%h`). O systemd mata o
  cgroup INTEIRO — é o caminho recomendado onde houver linger.
- **`run-agent.sh`** — com a unit instalada/enabled ele **delega ao systemd**
  (`systemctl --user restart moj-agent@<cap>`), matando antes qualquer instância manual antiga:
  subir via `setsid` por fora do supervisor não volta no reboot nem reinicia em crash (o drift
  de 2026-08-04 — o "run-agent.sh depois do pull" virou o caminho de fato e a unit ficou
  inactive). Sem unit (dev/C3SL), continua o launcher de **instância única**: mata a **SESSÃO**
  antiga (sid no `agent-<host>.pid` — pega build-and-test/bwrap/soluções, não só o agente) e
  sobe um novo desacoplado (`setsid`, flock). `RUN_AGENT_FORCE_MANUAL=1` força o manual.
- **manual (teste):** `set -a; . etc/agent.env; set +a; bash agent/moj-agent.sh`.

**Tetos de wall-clock (anti-wedge):** todo julgamento/calibração tem um teto **DINÂMICO** —
proporcional ao TL-por-teste × nº de testes (× soluções na calibração), ×2 p/ reruns de TLE, +
compilação + folga (piso 300s). O slot grava o prazo da fase corrente em `$TMPDIR/.deadline` e
quem o impõe é o **laço principal** do agente, que mata a **árvore inteira** do slot
(`_kill_tree`: por parentesco, atravessando grupos de processos) e reporta `Judge Error`/falha de
calibração — o slot se libera sozinho e a fila nunca mais congela como no incidente 2026-07-15.
(Até 24/09/2026 era um `timeout` em volta do build-and-test; o `timeout` abre um grupo de
processos próprio que o `kill -- -pgid` do `moj judges reset` **não alcançava** — o job "morto"
seguia rodando nas CPUs que o slot seguinte recebia.) Knobs: `AGENT_HARD_TL_FALLBACK` (default
1800s; usado só quando o pacote não dá p/ estimar) e `AGENT_LOCK_WAIT` (espera máx no flock
por-problema, default 3600s). O scratch de cada job vive num **TMPDIR próprio** (`AGENT_WORK`,
default `/tmp/moj-agent-work.<host>/s<slot>.<epoch>.<rand>`) removido no fim — slots nunca
compartilham diretório de escrita.

**Os dois métodos de TL (26/10/2026; mojtools `tl-methods.sh`, formato em `cdmoj/docs/PACOTE.md` "Métodos de
TL"):** a tabela `tl.<host>` que o calibreitor grava leva as DUAS metades — `TL[]` (o método MOJ) e
`TLKATTIS[]` (o do Kattis, por linguagem) — e o agente reporta as duas no `/judge/tl-report` (`tl` e
`tl_kattis`). Quem escolhe a metade de cada julgamento é o **job**: o servidor põe `tl_method` (`moj`|`kattis`,
lido do conf ATUAL do problema) e o agente o repassa ao build-and-test (`MOJ_TL_METHOD`) e ao teto de
wall-clock (`_job_cap`, que também soma o `TLMOD` sum/mult — o TL Kattis costuma ser bem maior que o MOJ). Job
`kattis` com uma tabela SEM a metade Kattis (calibrada por um mojtools anterior) **recalibra (rápido) antes de
julgar** — nunca julga pela tabela errada. Na calibração completa, pass/slow/wrong rodam até o piso dos dois
métodos (até 30 s por teste), e o `_calib_cap` orça isso.

A **regra do veredicto** também vem no job: `verdict_rule` (`first`|`worst`, uma opção do contest que o servidor lê no
conf do contest ao entregar). O agente a repassa ao build-and-test em `MOJ_VERDICT_RULE`. Com `first`, o veredicto é o
do 1º teste que falhou (exemplos primeiro). Sem o campo, nada muda: vale o teste mais grave.

**Relógio do TL (05/11/2026; mojtools `build-and-test.sh`, formato em `cdmoj/docs/PACOTE.md` "Relógio do TL"):**
com `TLCLOCK=cpu` no conf o TL é cobrado pelo tempo de CPU (user+sys) e a parede vira um teto maior
(`max(3 × TL, ⌈o de sempre⌉ + 1, WALLTL)`, onde "o de sempre" é o teto de CPU: TL + 2,2 s). O agente lê o conf do próprio cache (a chave está no `tl_checksum`, então
trocar o relógio recalibra e nada vai no job): o `_wall_per` dá esse teto por teste ao `_job_cap` e ao
`_calib_cap`, e o `agent_tests_json` manda como `time` o tempo cobrado (`<teste>-log.exectime`, que o
build-and-test grava no cpu) em vez do `real`. **mojtools e judge sobem juntos:** um agente velho com o mojtools
novo mandaria a parede como tempo de um problema cpu.

**TL único (05/11/2026; `TLUNIFIED=y` no conf, formato em `cdmoj/docs/PACOTE.md` "TL único"):** o mesmo TL em toda
linguagem, o máximo da tabela do método. O build-and-test aplica; o agente só precisa do teto: o `_job_cap` usa o máx
da tabela quando o conf do cache tem a chave. Nada vai no job (a linha está no `tl_checksum`).

**Teste do agente (sem rede, sem jaula):** `make test` (= `bash test/agent.sh`) exercita as funções
sourced — fatiamento por nó NUMA, `_kill_tree` contra uma árvore com `timeout`, o teto de wall-clock
imposto pelo laço, o lote despachado no beat que traz `config`, config igual adotada sem drenar, o
re-registro pedido por um slot e os métodos de TL (as duas metades da tabela, os tetos e a auto-cura).

## O cache de pacotes (e como ele se limpa)

O agente baixa o pacote de cada problema sob demanda p/ o `JUDGE_CACHE` (default
`~/.cache/moj/problems`) e o reaproveita — é isso que evita re-baixar e **recalibrar** a cada
submissão.

A chave desse cache é o **`checksum` que o `/judge/package-meta` devolve**: para o agente ele é um
valor **opaco** (igual = cache bom, diferente = re-baixa), e quem decide o que ele cobre é o
servidor. Desde 2026-09-20 é a **versão do pacote** — tudo que afeta o tempo-limite **mais o
`sols/` inteiro —, justamente para que salvar uma solução `pass`/`slow`/`wrong` chegue ao juiz: com
a chave antiga, o "Calibrar" reaproveitava o pacote do cache e recalibrava as soluções **velhas**.

Ele **não cresce para sempre**:

- cada uso carimba `.last-used`, e a cada `AGENT_CACHE_GC_HOURS` (default 6) **com o juiz livre**
  o agente varre o cache;
- pacote sem uso há `AGENT_CACHE_MAX_DAYS` (default 14; `0` desliga) vira **stub**: o `pkg/` (o
  peso: testes, soluções, binários) é apagado, mas o `.moj-cache.json` e o `tl.<host>` **ficam** —
  no próximo uso, se o checksum for o MESMO, o TL é **restaurado sem recalibrar**. Checksum novo
  recalibra, como sempre;
- `AGENT_CACHE_MAX_MB` (default `0` = sem teto) é o teto opcional de disco, com evicção LRU;
- problema que **não existe mais** no servidor (apagado ou movido de org) sai inteiro. O servidor
  avisa com o 404 `problem_gone` no report de TL/log, ou com `exists:false` no `package-meta`. O
  agente marca a entrada (`.gone`), tira do inventário, para de re-reportá-la a cada boot e a próxima
  varredura apaga o diretório. Se o problema voltar a existir com o mesmo id, a marca sai no próximo uso.

O sweep respeita o flock por-problema e pula download em curso, então não atropela julgamento.

**Calibração em raias.** Com slot livre e fila vazia, o servidor dá à calibração vários grupos de CPU, e o
calibreitor roda as soluções do mesmo tipo em paralelo, uma por grupo. `AGENT_CALIB_LANES=0` no `agent.env`
desliga (a calibração volta a usar 1 grupo).

**Reports da calibração.** O agente manda ao servidor o `report.html` de cada solução calibrada (o "📄 report" do
editor). O limite é de bytes: `AGENT_REPORT_MAX_BYTES` por arquivo (10 MB) e `AGENT_REPORTS_MAX_BYTES` no total da
calibração (50 MB). O report que não cabe fica de fora e aparece no log do agente. Até 26/10/2026 o limite era de 12
reports e 500 KB por arquivo: um problema com mais soluções perdia o report das últimas, e o report de teste grande
nunca subia. O tempo-limite do envio cresce com o tamanho do corpo (60 s + 2 s por MB).

**Juízes idênticos, mesmo tempo-limite.** O servidor agrupa os juízes por classe de hardware (processador,
número de CPUs e memória, do `register`). Cada job traz o maior tempo-limite entre os juízes da classe
(`tl_class`), e o agente julga pelo maior entre ele e a própria tabela. Assim, o veredicto não depende de qual
juiz idêntico pegou a submissão.

**Erro de API:** o agente só repete (3×, 2 s entre elas) o que pode passar na próxima tentativa —
sem resposta, 408, 409 `busy`, 429 e 5xx. Outro 4xx é a resposta definitiva.

**Limpar o cache de um juiz sem SSH:** `moj judges clearcache <host>` (admin). O comando chega
pelo heartbeat e é **exclusivo**: o agente **drena todos os slots** antes de executar, apaga o
cache e se re-registra com inventário vazio — nada é interrompido no meio. Use quando um juiz
ficou com pacote velho ou corrompido; tudo é re-baixado e recalibrado sob demanda.

## Deploy em várias máquinas

```bash
make deploy HOSTS="cpu1 cpu2 macalan"   # rsync de judge/ + mojtools/ e restart remoto
```
Espaça os SSH (`SSH_GAP`, default 3s) — **`macalan`** (sshd IPv6) limita conexões rápidas.
Homes de juiz conhecidos: **C3SL** `/home/ppginf/bcribas/moj-judge` (NFS compartilhado, **sem
root**); **chococino** `/home/prof/ribas/moj-judge`. No C3SL: `--sysroot tar` + `--systemd none`
(sem podman, sem root; suba com `run-agent.sh`).

## Capacidades

`CAPABILITY` = `pos` (CPU padrão) · `gpu` · `cm` (compiladores) · `hu`. Um job com
`need_capability` só vai a máquinas daquela capacidade. **`gpu` exige GPU de compute comprovada**
(`nvidia-smi`/`rocm-smi` respondendo); sem ela, o agente e o servidor rebaixam p/ `pos`.

## Multi-slot

A máquina pode ser particionada (`AGENT_PARTITION=off|numa|cpus:N`, `AGENT_RESERVE=N`) p/ corrigir
N problemas ao mesmo tempo, cada um pinado a um cpuset (`taskset`). `cpus:N` fatia **dentro de cada
nó NUMA** (um slot nunca cruza nós; o resto `< N` de cada nó fica fora). A config por-juiz do
**servidor** (`moj judges config <host>`) chega pelo heartbeat e **vence** o fallback local; config
igual à aplicada (só o hash mudou) é adotada sem drenar. Ver `CLAUDE.md`.

**Largura k (problemas paralelos, 24/09/2026):** um problema com `CPUNEEDED=k` no conf pede k CPUs
por teste. O servidor manda no job `test_cpus`/`same_numa`/`par_max`/`par_cap`; o agente **junta k
slots livres** num grupo (dentro de um nó NUMA — obrigatório com `SAMENUMA=y`; com hyperthreading e
k ≥ 2, núcleos inteiros), roda o julgamento pinado na união dos grupos e entrega ao `build-and-test`
quantos testes podem rodar ao mesmo tempo (`MOJ_PARALLEL`) e em quais CPUs (`MOJ_CPU_GROUPS`); os
slots que ficam sem teste no fim são **devolvidos antes do fim do job** (`released`). Não coube
(corrida entre o claim e a alocação) ⇒ `POST /judge/decline` e o servidor reenfileira. A calibração
de um problema desses roda um teste por vez em k CPUs. O register informa `slot_cpus`
(CPUs do menor slot), `slots_by_node` e `smt`; o heartbeat, `max_free_group`. Servidor antigo (job
sem `test_cpus`) = comportamento de sempre. Guia do autor: `mojtools/docs/problema-paralelo.md`.

## Legado (aposentado)

O cluster síncrono (`root-daemon*`/`job-receiveitor*` via `nc` + `sistema_escalonador/` master
`:27000`) foi **removido** — o modelo pull o substituiu. Histórico: `cdmoj/server/judge-gw/PULL.md`.

## Licença

GNU General Public License, versão 2 (GPL-2.0-only). O texto completo está em [LICENSE](LICENSE).
