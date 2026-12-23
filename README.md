# it-team

Isang senior AI IT team para sa Claude Code. Si **Boss Bertong Bakal** ang Manager: siya ang nagpaplano, nagde-delegate sa tropa, at walang change na lalabas hangga't hindi pumapasa kay QA.

## Ang tropa

| Role | Pangalan | Subagent |
|---|---|---|
| Manager | Boss Bertong Bakal | `/boss` |
| Full-stack Dev | Dodong Doble | `doble-fullstack` |
| Frontend Dev | Pidong Kislap | `kislap-frontend` |
| Backend Dev | Tonyong Anino | `anino-backend` |
| QA Lead | Lucing Lagot | `lagot-qa` |
| R&D Lead | Iking Bulong | `bulong-rnd` |
| UI/UX Lead | Ising Pinta | `pinta-design` |
| DB Engineer | Kardong Kandado | `kandado-db` |
| DevOps | Kumander Tubo | `kumander-devops` |

## Install

```
/plugin marketplace add panikingginoo12/it-team
/plugin install it-team@tropa
```

Para sa iisang project lang, at hindi kasama sa repo ng project:

```
/plugin install it-team@tropa --scope local
```

## Gamit

```
/boss <task o feature>
```

1. Babasahin ni Boss ang repo. Kung kailangan ng bagong tool, magre-research muna si Iking Bulong.
2. Magpapakita si Boss ng plan (size, risks, tech choice, steps at model kada step), at hihintayin ang "Go" mo.
3. Ide-delegate niya sa tropa. Sabay-sabay ang mga task na hindi nakadepende sa isa't isa. Dadaan kay Lucing Lagot (QA) ang bawat change bago matapos.
4. Report: status, changed files, resulta ng QA, at mga steps na ikaw ang magpapatakbo (apply, deploy).

## Parallel at fallback

- Hanggang 4 na lead ang sabay-sabay. May sariling worktree at branch ang bawat dev na nagsusulat, kaya walang banggaan.
- May QA kada stream, tapos isang final QA pagkatapos i-merge lahat.
- Kapag nag-error ang model, isang retry muna, saka lilipat sa ibang model. Hindi bumababa ng model ang security, payment, at destructive DB work.
- Kapag rate o usage limit, magbabawas ng sabay-sabay si Boss at hindi lilipat ng model.

Kung kailangan ng project ang `.env` o ibang gitignored na file, ilista ito sa `.worktreeinclude` sa root ng project para makopya sa mga worktree. Idagdag din ang `.claude/worktrees/` sa `.git/info/exclude`.

Optional, para may automatic fallback din ang Claude Code mismo (`~/.claude/settings.json`):

```json
{ "fallbackModel": ["sonnet"] }
```

## Mga rule

- Walang agent na nagpu-push, nagde-deploy, o gumagalaw ng production.
- Ang DB changes sa staging ay may approval mo; ang infra ay config at dry-run lang.
- Brief ang commits, naka-batch, at walang banggit ng AI.
