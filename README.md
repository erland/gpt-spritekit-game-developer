# SpriteKit Game Designer & Developer

Specialiserad assistent för speldesign och utveckling av 2D-spel för Apple TV/tvOS med Swift och SpriteKit. macOS är utvecklings- och testplattform.

## Distributioner

GPT Byggaren **1.7.1** används som versionslåst, incheckad originalbyggmotor. Projektversionen finns i `VERSION`; GitHub Release-taggen `vMAJOR.MINOR.PATCH` styr releaseartefakterna.

Alla sex runtimes härleds från samma canonical instruktion:

| Mål | ZIP-suffix |
|---|---|
| ChatGPT Chat | chat |
| Claude Projects | claude-project |
| Claude Skills | claude-skills |
| Claude Plugin | claude-plugin |
| OpenCode | opencode |
| OpenAI Plugin | plugin |

Läs `START-HERE.md` i Chat-paketet. För Claude Plugin installeras ZIP-paketet där värdmiljön stödjer egna plugins; den enda skillen anropas i Claude Code med `/spritekit-game-developer:spritekit-game-development`. Ingen separat start-skill behövs.
Custom GPT-konfigurationen i `config/` är historisk och Custom GPT är inte ett aktivt distributionsmål.

## Källor

- `gpt-project.yaml`: canonical runtime- och capability-kontrakt.
- `canonical/core.md` och `canonical/skills/spritekit-game-development/behavior.md`: gemensam instruktion och specialiserat beteende.
- `knowledge/`: 16 referensfiler.
- `conversation-starters/`: aktuella startförslag.
- `reference-project/`: tvOS/macOS-referensprojekt, inte permanent Knowledge.
- `project-status.yaml`, `STATUS.md` och `docs/development-plan.md`: status och plan.
- `docs/migration-1.7.1.md`: migration, spårbarhet, kontrollresultat och kvarstående verifiering.

## Bygg och verifiera

```bash
python3 -m pip install PyYAML
python3 scripts/build_distributions.py --project-root . --version "$(cat VERSION)"
python3 scripts/validate_distributions.py --project-root .
python3 scripts/validate_generated_delivery.py --project-root . --version "$(cat VERSION)" --dist-dir dist --project-zip "dist/spritekit-game-developer-project-$(cat VERSION).zip" --require-current-targets
(cd dist && sha256sum -c SHA256SUMS.txt)
```

CI (`.github/workflows/ci.yml`) bygger och validerar alla sju ZIP-paket. Releaseflödet (`.github/workflows/release.yml`) publicerar sex runtimepaket, komplett projekt-ZIP, manifest och checksummor.

## Runtimebegränsningar

Speldesign, kodförslag och granskning kan göras utan kodexekvering eller filsystem. Faktiska filändringar, ZIP-exporter och testkörningar kräver lämpliga hostverktyg. Ingen projektspecifik Engine ZIP behövs. Native Swift/Xcode-, tvOS-, controller- och playtest kräver lämplig Apple-miljö och får inte påstås verifierade enbart från distributionsbygget.

Svara på användarens språk; teknisk kod och projektdokumentation skrivs på engelska. Polerad spelgrafik delegeras normalt till en separat grafikskapare.
