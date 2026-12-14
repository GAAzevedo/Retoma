# Graph Report - retoma  (2026-12-14)

## Corpus Check
- 31 files · ~63,646 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 2, .woff2 2, .ico 1)

## Summary
- 660 nodes · 1792 edges · 29 communities (24 shown, 5 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 100 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `03d74d92`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- esc
- Processo principal e janelas
- Regras de dados e sincronização
- Login e conta (nuvem)
- Estado da tela e utilidades
- nav
- Concluir, adiar e distribuir
- Dados do pacote
- Tela de entrada (login obrigatório)
- showHint
- renderSettings
- Valores e datas (PC)
- Valores e datas (celular)
- Janela de login
- Instalador Windows (NSIS)
- Arquivo de dados (Store)
- Instalador (build)
- Ícone e assinatura (Windows)
- Testes e nuvem falsa
- Banco falso do celular (testes)
- Publicar atualização
- Pontes seguras (preload)
- Dependências do app
- Banco Supabase (SQL)
- Comandos npm
- Cache offline do celular
- renderPane

## God Nodes (most connected - your core abstractions)
1. `esc()` - 66 edges
2. `getClient()` - 29 edges
3. `renderSettings()` - 27 edges
4. `render()` - 27 edges
5. `showHint()` - 25 edges
6. `renderPane()` - 24 edges
7. `Sync` - 24 edges
8. `loadMeta()` - 22 edges
9. `withTimeout()` - 21 edges
10. `boot()` - 20 edges

## Surprising Connections (you probably didn't know these)
- `device()` --calls--> `normalize()`  [EXTRACTED]
  test/sync.test.js → src/core.js
- `device()` --calls--> `Sync`  [EXTRACTED]
  test/sync.test.js → src/sync.js
- `public.profiles` --references--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql
- `on_auth_user_created` --triggers--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql
- `public.workspaces` --references--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql

## Import Cycles
- None detected.

## Communities (29 total, 5 thin omitted)

### Community 0 - "esc"
Cohesion: 0.08
Nodes (85): acceptPending(), addDays(), allView(), askOutcome(), bizFields(), bizList(), bizOf(), bizTag() (+77 more)

### Community 1 - "Processo principal e janelas"
Cohesion: 0.07
Nodes (72): electron-updater, effectiveFeatures(), featureOn(), getSettings(), patchSettings(), acquireLock(), activeBusinesses(), afterChange() (+64 more)

### Community 2 - "Regras de dados e sincronização"
Cohesion: 0.09
Nodes (28): ACCENTS, applyFieldValues(), cleanColor(), cleanFields(), cleanPhone(), COLORS, createdFromId(), crypto (+20 more)

### Community 3 - "Login e conta (nuvem)"
Cohesion: 0.12
Nodes (50): @supabase/supabase-js, afterPrimaryLogin(), changePassword(), clearFails(), confirmPasswordReset(), confirmSignup(), currentUser(), deleteAccount() (+42 more)

### Community 4 - "Estado da tela e utilidades"
Cohesion: 0.05
Nodes (39): addTemplate(), allData, cfVals, collectTemplates(), companyInvites, delTemplate(), distPlan, doneAll (+31 more)

### Community 5 - "nav"
Cohesion: 0.14
Nodes (21): applySnooze(), checkNotifications(), closeBizMenu(), closeMsg(), closeSnooze(), deleteForever(), fillTemplate(), firstName() (+13 more)

### Community 6 - "Concluir, adiar e distribuir"
Cohesion: 0.11
Nodes (26): applyDistribute(), closeDistribute(), closeModal(), done(), flashSaved(), goHome(), moveItem(), persist() (+18 more)

### Community 7 - "Dados do pacote"
Cohesion: 0.20
Nodes (11): author, description, devDependencies, @electric-sql/pglite@0.2.17, electron-builder@^24.13.3, license, main, name (+3 more)

### Community 8 - "Tela de entrada (login obrigatório)"
Cohesion: 0.14
Nodes (31): gateCompany(), gateConfirm(), gateDone(), gateFinish(), gateForgot(), gateGoogle(), gateInvCode(), gateInvited() (+23 more)

### Community 9 - "showHint"
Cohesion: 0.15
Nodes (21): applyAccent(), checkUpdate(), closeGate(), copyPhone(), deleteAccountUi(), dialogBox(), exportUi(), loadMeta() (+13 more)

### Community 10 - "renderSettings"
Cohesion: 0.17
Nodes (16): accountSection(), addBiz(), addField(), dataSection(), editBiz(), editField(), fieldsEditor(), removeField() (+8 more)

### Community 11 - "Valores e datas (PC)"
Cohesion: 0.26
Nodes (10): addBusinessDays(), businessDays(), nextMonday(), parseValue(), planDistribution(), snoozeOptions(), sumValues(), toNum() (+2 more)

### Community 12 - "Valores e datas (celular)"
Cohesion: 0.26
Nodes (10): addBusinessDays(), businessDays(), nextMonday(), parseValue(), planDistribution(), snoozeOptions(), sumValues(), toNum() (+2 more)

### Community 13 - "Janela de login"
Cohesion: 0.30
Nodes (14): afterAuth(), authCall(), authChange(), authForgot(), authGoogle(), authLogin(), authMfa(), authResend() (+6 more)

### Community 14 - "Instalador Windows (NSIS)"
Cohesion: 0.33
Nodes (6): nsis, allowToChangeInstallationDirectory, deleteAppDataOnUninstall, oneClick, perMachine, shortcutName

### Community 16 - "Instalador (build)"
Cohesion: 0.29
Nodes (7): build, appId, artifactName, extraResources, files, productName, publish

### Community 17 - "Ícone e assinatura (Windows)"
Cohesion: 0.40
Nodes (5): win, icon, sign, signingHashAlgorithms, target

### Community 18 - "Testes e nuvem falsa"
Cohesion: 0.06
Nodes (29): fs, load(), path, readJson(), { app }, fs, LEGACY_DIRS, path (+21 more)

### Community 20 - "Publicar atualização"
Cohesion: 0.25
Nodes (7): version, dist, files, fs, path, types, url

### Community 21 - "Pontes seguras (preload)"
Cohesion: 0.25
Nodes (5): electron@^31.0.0, electron, { contextBridge, ipcRenderer }, { contextBridge, ipcRenderer }, { contextBridge, ipcRenderer }

### Community 22 - "Dependências do app"
Cohesion: 0.40
Nodes (5): dependencies, electron-updater@6.3.9, @supabase/supabase-js@2.118.0, ws@^8.22.2, ws

### Community 23 - "Banco Supabase (SQL)"
Cohesion: 0.09
Nodes (36): invites_email_idx, members_stamp, on_auth_user_created, public.accept_invite(), public.accept_my_invites(), public.cancel_invite(), public.create_invite(), public.delete_my_account() (+28 more)

### Community 25 - "Comandos npm"
Cohesion: 0.40
Nodes (5): scripts, build, publicar, start, test

### Community 29 - "renderPane"
Cohesion: 0.22
Nodes (10): changeMonth(), closePanel(), isLate(), renderCalendar(), renderPane(), selectDay(), setDonePer(), setPrioFilter() (+2 more)

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `electron` connect `Pontes seguras (preload)` to `Processo principal e janelas`, `Testes e nuvem falsa`, `Login e conta (nuvem)`, `Dados do pacote`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `render()` (e.g. with `restoreDone()` and `setBizFilter()`) actually correct?**
  _`render()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `esc` be split into smaller, more focused modules?**
  _Cohesion score 0.07507002801120448 - nodes in this community are weakly interconnected._
- **Why does `Sync` connect `Regras de dados e sincronização` to `Processo principal e janelas`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Processo principal e janelas` be split into smaller, more focused modules?**
  _Cohesion score 0.0673274094326726 - nodes in this community are weakly interconnected._
- **Why does `build` connect `Instalador (build)` to `Ícone e assinatura (Windows)`, `Instalador Windows (NSIS)`, `Dados do pacote`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._
- **Should `Regras de dados e sincronização` be split into smaller, more focused modules?**
  _Cohesion score 0.08635703918722787 - nodes in this community are weakly interconnected._