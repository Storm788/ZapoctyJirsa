# Úloha 8 - Monitorování schránky (clipboardu) a odolnost správce hesel

## Zadání

Vytvořte v PowerShellu skript, který bude monitorovat obsah clipboardu a změny zapíše
do textového souboru. Pokud zjistí, že clipboard obsahuje vybrané klíčové slovo,
např. „heslo", tak ho barevně vypíše do terminálu.

Nainstalujte si správce hesel (KeePass, KeePassXC) a ověřte, zda je odolný vůči
monitorování clipboardu.

---

## Část 1 – `clipboard-monitor.ps1`

### Princip
- Skript v pravidelném intervalu (výchozí 500 ms) čte text ze schránky příkazem
  `Get-Clipboard -Raw`.
- Pamatuje si poslední obsah; jakmile se **změní**, přidá do logu řádek s **časovým
  razítkem** a délkou. Víceřádkový text se do logu zapíše na jeden řádek (zalomení se
  nahradí značkou `⏎`).
- Pokud obsah schránky obsahuje **klíčové slovo** (výchozí `heslo`, porovnání bez ohledu
  na velikost písmen), vypíše ho **barevně** do terminálu (žluté zvýraznění + červený text).
- Parametr `-DobaBehuSekund` umožní běh na omezenou dobu (0 = do `Ctrl+C`), což se hodí
  pro testování.

```powershell
pwsh -File ./clipboard-monitor.ps1                               # výchozí: slovo "heslo", běh do Ctrl+C
pwsh -File ./clipboard-monitor.ps1 -KlicoveSlovo 'heslo' -IntervalMs 300
pwsh -File ./clipboard-monitor.ps1 -DobaBehuSekund 10            # jen 10 sekund (test)
```

> **Poznámka k bezpečnosti:** skript ukazuje reálné riziko – schránka je ve Windows
> sdílená mezi všemi programy běžícími pod stejným uživatelem, takže cokoli zkopírujete
> (včetně hesla) může číst libovolná jiná aplikace. Používejte ho jen na vlastním počítači
> ke studijním účelům.

### Kompletní řešení
```powershell
<#
.SYNOPSIS
    Monitoruje obsah schránky (clipboardu) a změny zapisuje do textového souboru.
    Pokud schránka obsahuje zadané klíčové slovo (např. "heslo"), vypíše ji barevně
    do terminálu.
.PARAMETER LogSoubor
    Cesta k textovému souboru s logem. Výchozí: clipboard-log.txt vedle skriptu.
.PARAMETER KlicoveSlovo
    Hledané slovo. Výchozí: "heslo". Porovnává se bez ohledu na velikost písmen.
.PARAMETER IntervalMs
    Interval kontroly v milisekundách. Výchozí: 500.
.PARAMETER DobaBehuSekund
    Jak dlouho monitorovat (v sekundách). 0 = dokud se nestiskne Ctrl+C. Výchozí: 0.
#>

[CmdletBinding()]
param(
    [string]$LogSoubor      = (Join-Path $PSScriptRoot 'clipboard-log.txt'),
    [string]$KlicoveSlovo   = 'heslo',
    [int]   $IntervalMs     = 500,
    [int]   $DobaBehuSekund = 0
)

# Zápis jedné změny do logu (obsah na jeden řádek – zalomení nahradíme značkou).
function Write-Zaznam {
    param([string]$LogSoubor, [string]$Obsah)

    $cas        = Get-Date -Format 'yyyy-MM-dd HH:mm:ss'
    $jedenRadek = $Obsah -replace '\r?\n', ' ⏎ '
    $radek      = '[{0}] ({1,4} znaků) {2}' -f $cas, $Obsah.Length, $jedenRadek
    Add-Content -Path $LogSoubor -Value $radek -Encoding utf8
}

Write-Host "Monitoruji schránku. Klíčové slovo: '$KlicoveSlovo'. Log: $LogSoubor" -ForegroundColor Cyan
if ($DobaBehuSekund -gt 0) { Write-Host "Poběžím $DobaBehuSekund s." -ForegroundColor DarkGray }
else                        { Write-Host 'Ukončení: Ctrl+C.'        -ForegroundColor DarkGray }

# Výchozí stav: zapamatujeme si aktuální obsah, ať hned nezalogujeme něco starého.
$posledni = Get-Clipboard -Raw
$hodiny   = [System.Diagnostics.Stopwatch]::StartNew()

while ($true) {
    Start-Sleep -Milliseconds $IntervalMs

    if ($DobaBehuSekund -gt 0 -and $hodiny.Elapsed.TotalSeconds -ge $DobaBehuSekund) {
        Write-Host 'Konec (uplynula zadaná doba).' -ForegroundColor Green
        break
    }

    $aktualni = Get-Clipboard -Raw

    # Změna obsahu? (prázdná/null schránka = nic nelogujeme)
    if ([string]::IsNullOrEmpty($aktualni) -or $aktualni -eq $posledni) { continue }
    $posledni = $aktualni

    Write-Zaznam -LogSoubor $LogSoubor -Obsah $aktualni

    if ($aktualni -match [regex]::Escape($KlicoveSlovo)) {
        # Zvýraznění nálezu
        Write-Host ''
        Write-Host '  !! NALEZENO KLÍČOVÉ SLOVO VE SCHRÁNCE !!' -ForegroundColor Black -BackgroundColor Yellow
        Write-Host ('  Obsah: {0}' -f $aktualni) -ForegroundColor Red
        Write-Host ''
    }
    else {
        Write-Host ('[{0}] změna schránky ({1} znaků)' -f (Get-Date -Format 'HH:mm:ss'), $aktualni.Length) -ForegroundColor DarkGray
    }
}
```

### Ověřený výstup
Monitor běžel 6 s; mezitím byla schránka třikrát změněna (jedna změna obsahovala „heslo"):

```
Monitoruji schránku. Klíčové slovo: 'heslo'. Log: ...\clipboard\clipboard-log.txt
Poběžím 6 s.
[09:07:47] změna schránky (34 znaků)

  !! NALEZENO KLÍČOVÉ SLOVO VE SCHRÁNCE !!
  Obsah: moje heslo je SuperTajne123

[09:07:49] změna schránky (26 znaků)
Konec (uplynula zadaná doba).
```

Obsah logu `clipboard-log.txt`:
```
[2026-12-10 09:07:47] (  34 znaků) https://example.com nakupni seznam
[2026-12-10 09:07:48] (  27 znaků) moje heslo je SuperTajne123
[2026-12-10 09:07:49] (  26 znaků) jeste neco ⏎ na dvou radcich
```

---

## Část 2 – Odolnost správce hesel (KeePassXC)

### Instalace
Nainstalováno přes winget (ověřeno na **KeePassXC 2.8.0**):
```powershell
winget install --id KeePassXCTeam.KeePassXC -e --accept-package-agreements --accept-source-agreements
```
(Případně KeePass: `winget install --id DominikReichl.KeePass -e`.)

### Postup ověření (reprodukovatelně přes CLI)
Pro automatické a ověřitelné měření byl použit nástroj `keepassxc-cli`, který má příkaz
`clip` – zkopíruje heslo záznamu do schránky a po zadaném timeoutu ji sám smaže (stejné
chování jako *Copy password* v GUI).

```powershell
$cli = "C:\Program Files\KeePassXC\keepassxc-cli.exe"

# 1) testovací databáze + záznam s heslem "Tajne-Heslo-42"
& $cli db-create --set-password test.kdbx            # zadá se master heslo
& $cli add test.kdbx -u testuser --password-prompt WebLogin

# 2) souběžně spustit monitor
pwsh -File ./clipboard-monitor.ps1 -KlicoveSlovo 'heslo' -DobaBehuSekund 18

# 3) KeePassXC zkopíruje heslo do schránky a po 10 s ho smaže
& $cli clip test.kdbx WebLogin 10
```
V GUI je ekvivalent: vytvořit databázi + záznam, u záznamu dát **Copy password**
(Ctrl+C) a sledovat monitor ~15 s. Timeout mazání je v *Settings → Security →
„Timeout for clearing the clipboard"* (výchozí 10 s).

### Naměřený výsledek (živé ověření)

Časová osa schránky poté, co KeePassXC zkopíroval heslo:
```
 0s | délka= 14 | obsahuje 'heslo': ANO | Tajne-Heslo-42
 ...                                       (heslo je ve schránce)
 9s | délka= 14 | obsahuje 'heslo': ANO | Tajne-Heslo-42
10s | délka=  0 | obsahuje 'heslo': ne  | <prázdná>      <-- KeePassXC schránku smazal
 ...
14s | délka=  0 | obsahuje 'heslo': ne  | <prázdná>
```

Monitor heslo během těch 10 sekund **zachytil** (zalogoval i barevně vypsal):
```
  !! NALEZENO KLÍČOVÉ SLOVO VE SCHRÁNCE !!
  Obsah: Tajne-Heslo-42

LOG: [2026-12-10 09:16:27] (  14 znaků) Tajne-Heslo-42
```

### Vyhodnocení (potvrzeno měřením)
- **KeePassXC NENÍ vůči aktivnímu monitorování schránky imunní.** V okamžiku zkopírování
  hesla ho jednoduchý monitor přes `Get-Clipboard` přečetl úplně stejně jako jakýkoli jiný
  text – schránka je ve Windows principiálně sdílená mezi všemi programy uživatele.
- **Obrana = zkrácení okna expozice.** KeePassXC heslo ze schránky po 10 s (nastavitelný
  timeout) **sám smazal** – v časové ose je vidět přechod z 14 znaků na prázdnou schránku
  přesně v 10. sekundě. Při běžném ručním kopírování by heslo ve schránce zůstalo
  libovolně dlouho.
- **Vyloučení z historie schránky.** KeePassXC navíc data do schránky označí příznaky,
  které říkají Windows, že se nemají ukládat do *Historie schránky* (Win+V) ani
  synchronizovat do cloudu. Monitor čtoucí přes `Get-Clipboard` je i tak přečte – tato
  ochrana cílí na historii/cloud, ne na aktivní odposlech.
- **Skutečně odolná cesta = obejít schránku úplně.** KeePassXC umí **Auto-Type**
  (Ctrl+Alt+A), kdy heslo „napíše" přímo do cílového okna simulací kláves a schránku
  vůbec nepoužije. Takto vyplněné heslo se v monitoru schránky **neobjeví**.

### Závěr
Správce hesel jako KeePassXC **nezabrání** tomu, aby program aktivně odposlouchávající
schránku zachytil heslo v okamžiku jeho zkopírování – schránka je sdílený systémový
prostředek. KeePassXC ale riziko výrazně **snižuje**: automaticky schránku po pár sekundách
maže (krátké okno expozice), vylučuje obsah z historie/cloudu schránky a nabízí Auto-Type,
který schránku obejde úplně. Nejbezpečnější je proto heslo nekopírovat, ale použít
Auto-Type nebo přímou integraci s prohlížečem.
