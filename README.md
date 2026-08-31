# A1mail — stažení

Desktopový e-mailový klient A1 GEN. Tady jsou jen hotové aplikace; zdrojový kód
je v soukromém repozitáři.

## Stáhnout

**[➜ Poslední verze](../../releases/latest)**

Vyberte podle procesoru svého Macu:

| Váš Mac | Soubor |
| --- | --- |
| Apple silicon (M1 – M4) | `A1mail-<verze>-arm64.dmg` |
| Intel | `A1mail-<verze>-x64.dmg` |

**Nevíte, který máte?** Menu  → *O tomto Macu*. Když je u položky *Čip*
napsáno „Apple M…", vezměte **arm64**. Když je tam *Procesor Intel*, vezměte
**x64**. Stažení špatné varianty se nespustí — nic se nerozbije, jen ji smažte
a stáhněte tu druhou.

Soubory `.zip` a `latest-mac.yml` si stahuje aplikace sama kvůli aktualizacím,
ručně je nepotřebujete.

## Instalace

1. Otevřete stažený `.dmg`.
2. Přetáhněte **A1mail** do složky **Aplikace**.
3. Spusťte ho.

To je celé. Aplikace je podepsaná vývojářským certifikátem a notarizovaná
Applem, takže se otevře normálně — žádné „otevřít přes pravé tlačítko" ani
varování, že je poškozená.

## Aktualizace

Aplikace se aktualizuje sama: **Nastavení → Aktualizace**. Novou verzi si
najde, stáhne až na vaše potvrzení a nainstaluje při dalším zavření. Stahovat
`.dmg` znovu tedy potřebujete jen při první instalaci.

## První spuštění

Přidejte si účet přes **Přidat účet**. Potřebujete adresu, heslo a — pokud
poskytovatele A1mail nezná — adresy serverů IMAP a SMTP od svého IT.

Hesla se ukládají zašifrovaná v systémové Klíčence a neopouštějí váš počítač.

## Něco nefunguje?

V aplikaci je log, který obvykle řekne přesnou příčinu:

```
~/Library/Application Support/a1mail/logs/main.log
```

Pošlete jeho konec spolu s popisem problému.
