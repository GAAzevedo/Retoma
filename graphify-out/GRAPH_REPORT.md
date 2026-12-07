# Graph Report - retoma  (2026-12-07)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 660 nodes · 1789 edges · 29 communities (24 shown, 5 thin omitted)
- Extraction: 94% EXTRACTED · 6% INFERRED · 0% AMBIGUOUS · INFERRED: 100 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `5b3c64fb`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Relatório, painel e negócios
- Processo principal e janelas
- Regras de dados e sincronização
- Login e conta (nuvem)
- Estado da tela e utilidades
- Clientes, telefone e concluídos
- Concluir, adiar e distribuir
- Dados do pacote
- Tela de entrada (login obrigatório)
- Configurações e negócios
- Boas-vindas, assistente e tour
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
- Listas, calendário e datas

## God Nodes (most connected - your core abstractions)
1. `esc()` - 65 edges
2. `getClient()` - 29 edges
3. `render()` - 27 edges
4. `renderSettings()` - 27 edges
5. `showHint()` - 25 edges
6. `Sync` - 24 edges
7. `renderPane()` - 24 edges
8. `loadMeta()` - 22 edges
9. `withTimeout()` - 21 edges
10. `boot()` - 20 edges

## Surprising Connections (you probably didn't know these)
- `device()` --calls--> `Sync`  [EXTRACTED]
  test/sync.test.js → src/sync.js
- `device()` --calls--> `normalize()`  [EXTRACTED]
  test/sync.test.js → src/core.js
- `on_auth_user_created` --triggers--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql
- `public.accept_my_invites()` --reads_from--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql
- `public.create_invite()` --reads_from--> `auth.users`  [EXTRACTED]
  supabase/schema.sql → test/prelude.sql

## Import Cycles
- None detected.

## Communities (29 total, 5 thin omitted)

### Community 0 - "Relatório, painel e negócios"
Cohesion: 0.16
Nodes (33): bizList(), bizOf(), bizTag(), checkDup(), closeReport(), companySection(), detailHtml(), doneDay() (+25 more)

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
Nodes (48): addTemplate(), allData, bizFields(), cfChips(), cfVals, closeMsg(), closeSnooze(), collectTemplates() (+40 more)

### Community 5 - "Clientes, telefone e concluídos"
Cohesion: 0.27
Nodes (10): clientsView(), dateLabel(), digits(), doneCard(), doneWhen(), fmtPhone(), historyHint(), phoneKey() (+2 more)

### Community 6 - "Concluir, adiar e distribuir"
Cohesion: 0.09
Nodes (37): applyDistribute(), applySnooze(), checkNotifications(), closeBizMenu(), closeDistribute(), closeModal(), done(), flashSaved() (+29 more)

### Community 7 - "Dados do pacote"
Cohesion: 0.20
Nodes (11): author, description, devDependencies, @electric-sql/pglite@0.2.17, electron-builder@^24.13.3, license, main, name (+3 more)

### Community 8 - "Tela de entrada (login obrigatório)"
Cohesion: 0.32
Nodes (17): gateCompany(), gateConfirm(), gateDone(), gateFinish(), gateForgot(), gateGoogle(), gateInvCode(), gateInvited() (+9 more)

### Community 9 - "Configurações e negócios"
Cohesion: 0.10
Nodes (45): acceptPending(), accountSection(), addBiz(), addField(), applyAccent(), cancelInvite(), checkUpdate(), closeGate() (+37 more)

### Community 10 - "Boas-vindas, assistente e tour"
Cohesion: 0.15
Nodes (18): endTour(), mainCompany(), maybeWelcome(), nextTour(), openCompanySetup(), openWizard(), renderRoleChip(), renderWizard() (+10 more)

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

### Community 29 - "Listas, calendário e datas"
Cohesion: 0.11
Nodes (41): addDays(), allView(), byPrio(), calView(), changeMonth(), closePanel(), daysBetween(), doneFx() (+33 more)

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `electron` connect `Pontes seguras (preload)` to `Processo principal e janelas`, `Testes e nuvem falsa`, `Login e conta (nuvem)`, `Dados do pacote`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `render()` (e.g. with `restoreDone()` and `setBizFilter()`) actually correct?**
  _`render()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Processo principal e janelas` be split into smaller, more focused modules?**
  _Cohesion score 0.0673274094326726 - nodes in this community are weakly interconnected._
- **Why does `Sync` connect `Regras de dados e sincronização` to `Processo principal e janelas`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Regras de dados e sincronização` be split into smaller, more focused modules?**
  _Cohesion score 0.08635703918722787 - nodes in this community are weakly interconnected._
- **Why does `build` connect `Instalador (build)` to `Ícone e assinatura (Windows)`, `Instalador Windows (NSIS)`, `Dados do pacote`?**
  _High betweenness centrality (0.024) - this node is a cross-community bridge._
- **Should `Login e conta (nuvem)` be split into smaller, more focused modules?**
  _Cohesion score 0.12337662337662338 - nodes in this community are weakly interconnected._