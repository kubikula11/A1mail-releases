# A1mail — sestavení

Tady žijí jen **binárky A1mailu** pro automatické aktualizace. Zdrojový kód je
v soukromém repozitáři `kubikula11/A1mail`.

Aplikace si sem sama chodí pro nové verze, takže tenhle repozitář musí zůstat
veřejný — díky tomu v sobě A1mail nenese žádný přístupový token.

## Instalace

Stáhněte si `.dmg` z [posledního vydání](../../releases/latest) a přetáhněte
A1mail do Aplikací. Aplikace zatím není notarizovaná, takže při prvním spuštění
na ni klikněte pravým tlačítkem a zvolte **Otevřít**.

Další aktualizace už proběhnou přímo v aplikaci: **Nastavení → Aktualizace**.

## Soubory ve vydání

| Soubor | K čemu je |
| --- | --- |
| `A1mail-<verze>.dmg` | ruční instalace |
| `A1mail-<verze>-arm64-mac.zip` | odsud se instalují automatické aktualizace |
| `latest-mac.yml` | seznam verzí, který aplikace čte |

Sestaveno pro Apple Silicon (arm64).
