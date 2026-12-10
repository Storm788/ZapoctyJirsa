# Úloha 3 – Aliasy, záloha a obnova (JSON / XML)

## Zadání

Vytvořte alias `np` (notepad.exe) a `ct` (control.exe). Oba aliasy si zálohujte do
formátu **JSON** a také do formátu **XML**. Potom oba aliasy smažte a obnovte je
z JSON souboru. Znovu je smažte a obnovte z XML souboru.

---

## Řešení

Jeden skript, který projde celý cyklus:
vytvoření → záloha JSON+XML → smazání → obnova z JSON → smazání → obnova z XML.

| Soubor | Obsah |
|--------|-------|
| [`aliasy.ps1`](aliasy.ps1) | Skript provádějící celý cyklus |
| [`aliasy.json`](aliasy.json) | Záloha ve formátu JSON (vznikne po spuštění) |
| [`aliasy.xml`](aliasy.xml) | Záloha ve formátu XML / CLIXML (vznikne po spuštění) |

```powershell
pwsh -File ./aliasy.ps1
```

### Princip

1. **Vytvoření** – `New-Alias np notepad.exe` a `New-Alias ct control.exe`.
   Aliasy se vytvářejí v **globálním scope** (`-Scope Global`), aby po doběhnutí
   skriptu zůstaly k dispozici i v aktuální relaci PowerShellu.
2. **Záloha JSON** – protože celý objekt `AliasInfo` obsahuje i odkazy na moduly apod.,
   které se do JSON serializovat nehodí, uloží se jen podstatné vlastnosti
   (`Name`, `Definition`, `Description`) přes `ConvertTo-Json`.
3. **Záloha XML** – `Export-Clixml` serializuje celé objekty `AliasInfo` do formátu
   CLIXML (nativní serializace PowerShellu).
4. **Smazání** – `Remove-Alias -Scope Global`.
5. **Obnova z JSON** – `Get-Content | ConvertFrom-Json` a pro každou položku
   `New-Alias`.
6. **Obnova z XML** – `Import-Clixml` a pro každou položku `New-Alias`.

Mezi jednotlivými kroky skript vždy vypíše aktuální stav aliasů, takže je vidět,
že po smazání opravdu zmizí a po obnově se znovu objeví.

### Kompletní řešení (`aliasy.ps1`)

```powershell
# Úloha 2: Aliasy np (notepad.exe) a ct (control.exe)
#   1. Vytvoření aliasů
#   2. Záloha do JSON a do XML
#   3. Smazání a obnova z JSON
#   4. Smazání a obnova z XML
#
# Aliasy se vytvářejí v globálním scope, aby po doběhnutí skriptu zůstaly
# k dispozici i v aktuální relaci PowerShellu.

$nazvy      = 'np', 'ct'
$slozka     = $PSScriptRoot
$jsonSoubor = Join-Path $slozka 'aliasy.json'
$xmlSoubor  = Join-Path $slozka 'aliasy.xml'

function Show-Aliasy {
    param([string]$Nadpis)

    Write-Host "`n=== $Nadpis ===" -ForegroundColor Cyan
    $aliasy = Get-Alias -Name $nazvy -ErrorAction SilentlyContinue
    if ($aliasy) {
        $aliasy | Format-Table Name, Definition, Description -AutoSize | Out-Host
    } else {
        Write-Host '(žádné aliasy np/ct neexistují)' -ForegroundColor Yellow
    }
}

function Remove-MojeAliasy {
    foreach ($n in $nazvy) {
        if (Test-Path "Alias:$n") {
            Remove-Alias -Name $n -Scope Global -Force
        }
    }
}

# --- 1. Vytvoření aliasů ---------------------------------------------------
Remove-MojeAliasy
New-Alias -Name np -Value notepad.exe -Description 'Poznámkový blok' -Scope Global
New-Alias -Name ct -Value control.exe -Description 'Ovládací panely'  -Scope Global
Show-Aliasy '1) Vytvořené aliasy'

# --- 2. Záloha do JSON a XML -----------------------------------------------
# JSON: ukládáme jen podstatné vlastnosti (celý AliasInfo obsahuje i odkazy
#       na moduly apod., které se do JSON serializovat nehodí).
Get-Alias -Name $nazvy |
    Select-Object Name, Definition, Description |
    ConvertTo-Json |
    Set-Content -Path $jsonSoubor -Encoding utf8

# XML: Export-Clixml serializuje celé objekty AliasInfo do formátu CLIXML.
Get-Alias -Name $nazvy | Export-Clixml -Path $xmlSoubor

Write-Host "`n2) Záloha vytvořena:" -ForegroundColor Green
Write-Host "   JSON: $jsonSoubor"
Write-Host "   XML : $xmlSoubor"

# --- 3. Smazání a obnova z JSON --------------------------------------------
Remove-MojeAliasy
Show-Aliasy '3a) Po smazání (před obnovou z JSON)'

Get-Content -Path $jsonSoubor -Raw |
    ConvertFrom-Json |
    ForEach-Object {
        New-Alias -Name $_.Name -Value $_.Definition -Description $_.Description -Scope Global
    }
Show-Aliasy '3b) Obnoveno z JSON'

# --- 4. Smazání a obnova z XML ---------------------------------------------
Remove-MojeAliasy
Show-Aliasy '4a) Po smazání (před obnovou z XML)'

Import-Clixml -Path $xmlSoubor |
    ForEach-Object {
        New-Alias -Name $_.Name -Value $_.Definition -Description $_.Description -Scope Global
    }
Show-Aliasy '4b) Obnoveno z XML'

Write-Host "`nHotovo. Aliasy np a ct jsou aktivní v této relaci." -ForegroundColor Cyan
```

### Obsah zálohy JSON

```json
[
  {
    "Name": "np",
    "Definition": "notepad.exe",
    "Description": "Poznámkový blok"
  },
  {
    "Name": "ct",
    "Definition": "control.exe",
    "Description": "Ovládací panely"
  }
]
```

### Ověřený výstup

```
=== 1) Vytvořené aliasy ===
Name Definition  Description
---- ----------  -----------
np   notepad.exe Poznámkový blok
ct   control.exe Ovládací panely

2) Záloha vytvořena:
   JSON: ...\ukol2\aliasy.json
   XML : ...\ukol2\aliasy.xml

=== 3a) Po smazání (před obnovou z JSON) ===
(žádné aliasy np/ct neexistují)

=== 3b) Obnoveno z JSON ===
Name Definition  Description
---- ----------  -----------
np   notepad.exe Poznámkový blok
ct   control.exe Ovládací panely

=== 4a) Po smazání (před obnovou z XML) ===
(žádné aliasy np/ct neexistují)

=== 4b) Obnoveno z XML ===
Name Definition  Description
---- ----------  -----------
np   notepad.exe Poznámkový blok
ct   control.exe Ovládací panely
```

Výpis potvrzuje celý cyklus: po obou smazáních aliasy zmizí a po obnově z JSON
i z XML se vždy správně vrátí i s popisem (`Description`).

> **Poznámka:** `Export-Clixml` / `Import-Clixml` je nativní XML serializace
> PowerShellu (CLIXML). Zachová celé objekty, takže je pro aliasy pohodlnější než JSON,
> u kterého je nutné ručně vybrat vlastnosti a při obnově je znovu složit.
