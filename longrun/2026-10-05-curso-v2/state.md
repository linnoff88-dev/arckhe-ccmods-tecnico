# Estado ê¢â¬â atualizado 2026-10-05 18:45

## Funciona
- SPEC (context/SPEC.md) com mapa congelado 4êâ4êâ6 e comandos Tier A rodados aqui.
- Gerador copiado do curso-agent-runtime (montar/lint/checar-navegador), courseId ccmt; lint com checagem anti-invenêÂ§êÂ£o de API.
- Modelo context/corpos/modulo-1-1.html ê¢â â LINT OK.
- 16 mêÂ³dulos + 4 êÂ­ndices + landing escritos; LINT OK; checar-navegador 42/42; exemplos de cêÂ³digo extraêÂ­dos e validados (claude plugin validate) ê¢â¬â os que falham sêÂ£o trechos rotulados ou o exemplo propositalmente errado da pegadinha 1.
- Capa (flux, cena temêÂ¡tica). Repo linnoff88-dev/ccmods-tecnico publicado (05a9576), Pages via Actions configurado.

## Falta
- Prompts de entrevista (ARCKHê-mods + prompts-prontos): ver ~/projetos/output/cursos-mods/CONTINUAR-PROMPTS-ENTREVISTA.md
- Pages no ar (incidente do GitHub Actions: runners nêÂ£o alocam; vigia em scratchpad/vigia-pages.sh redispara). Depois: portal (curso em platformsData + trilha ê°Å¸âÂ¥ê¯Â¸Â Claude Code + updatesData + enrichment curso:ccmods-tecnico).
- PendêÂªncias paralelas desta sessêÂ£o:
  - claude-mods-starter-kit: Pages travado no incidente do GitHub Actions; redisparado run 37368206172. Depois: registrar EN/ES em portal/src/data/translated-courses.ts.
  - curso-agent-runtime no portal: patch em /tmp/claude-1000/-home-nmaldaner-projetos-wifi/d9283068-d105-468a-b00a-a8d64c3b4f42/scratchpad/portal-agent-runtime.patch ê¢â¬â aplicar sêÂ³ quando https://linnoff88-dev.github.io/arckhe-ccmods-tecnico/ der 200 (Pages legacy dele tambêÂ©m travado). Outra sessêÂ£o traduz esse curso (en/, i18n/ nêÂ£o commitados) ê¢â¬â nêÂ£o mexer no repo.
  - Curso bêÂ¡sico v6: o usuêÂ¡rio precisa invocar /formato-curso-v6 sozinho (skill bloqueada para o modelo). Brief: ~/projetos/output/cursos-mods/BRIEF.md.

## Como retomar
```
cd ~/projetos/ccmods-tecnico
python3 scripts/montar.py && python3 scripts/lint.py
```
