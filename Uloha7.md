# Úloha 7 – Procházení adresářové struktury

## Zadání

Vytvořte v PowerShellu konzolovou aplikaci pro procházení adresářové struktury.
Po spuštění program zobrazí aktuální cestu k adresáři. Vypíše základní informace o jeho
obsahu: počet souborů, velikost nejmenšího souboru, velikost největšího souboru. Vypíše
očíslovaný seznam podadresářů.

**Ovládání:** Zadáním čísla odpovídajícího adresáři uživatel vstoupí do vybraného
podadresáře. Stiskem klávesy **U** přejde o jednu úroveň výše. Stiskem klávesy **Q**
program ukončí.

---

## Řešení

```powershell
pwsh -File ./prochazeni-adresaru.ps1                 # začne v aktuálním adresáři
pwsh -File ./prochazeni-adresaru.ps1 -Start C:\Windows
```

### Princip

- **Aktuální adresář** je držen jako objekt `System.IO.DirectoryInfo`. Pohyb „o úroveň
  výš" je pak jen jeho vlastnost `.Parent` (v kořeni je `$null`, takže se dál nejde).
- **Obsah** se načítá odděleně: soubory přes `Get-ChildItem -File`, podadresáře přes
  `Get-ChildItem -Directory`. Není tak potřeba filtrovat `PSIsContainer`.
- **Statistika** (nejmenší / největší / celková velikost) se spočítá jedním průchodem
  přes `Measure-Object -Property Length -Minimum -Maximum -Sum`. Pokud v adresáři nejsou
  žádné soubory, zobrazí se pomlčka.
- **Velikost** se převádí na čitelný tvar (B/KB/MB/GB/TB) dělením 1024 v cyklu přes pole
  jednotek.
- **Ovládání** řeší `switch -regex`:
  - `^\d+$` → vstup do podadresáře (s kontrolou rozsahu 1..počet),
  - `^[Uu]$` → o úroveň výš,
  - `^[Qq]$` → konec (`return`),
  - cokoli jiného → chybová hláška a smyčka pokračuje.
- Čtení obsahu je ošetřeno (`-ErrorAction SilentlyContinue`), takže adresář bez
  přístupových práv aplikaci neshodí.

### Kompletní řešení
```powershell
<#
.SYNOPSIS
    Konzolová aplikace pro procházení adresářové struktury.
.DESCRIPTION
    Po spuštění zobrazí aktuální cestu, počet souborů v adresáři, velikost
    nejmenšího a největšího souboru a očíslovaný seznam podadresářů.

    Ovládání:
      <číslo>  vstup do příslušného podadresáře
      U        o jednu úroveň výše
      Q        ukončení programu
.PARAMETER Start
    Adresář, kde procházení začne. Výchozí je aktuální adresář.
#>

[CmdletBinding()]
param(
    [string]$Start = $PWD.ProviderPath
)

# Velikost v bajtech -> čitelný řetězec. Dělí 1024 dokud se vejde do další jednotky.
function ConvertTo-CitelnaVelikost {
    param([long]$Bajtu)

    $jednotky = 'B', 'KB', 'MB', 'GB', 'TB'
    $index = 0
    $hodnota = [double]$Bajtu

    while ($hodnota -ge 1024 -and $index -lt ($jednotky.Count - 1)) {
        $hodnota /= 1024
        $index++
    }

    if ($index -eq 0) { return "$Bajtu B" }          # bajty bez desetinných míst
    return '{0:N2} {1}' -f $hodnota, $jednotky[$index]
}

# Vykreslí jednu „obrazovku" pro daný adresář a vrátí pole jeho podadresářů.
function Show-Obrazovka {
    param([System.IO.DirectoryInfo]$Adresar)

    try { Clear-Host } catch { }   # Clear-Host selže jen při přesměrovaném vstupu (bez konzole)
    Write-Host ('Aktuální cesta: {0}' -f $Adresar.FullName) -ForegroundColor Cyan
    Write-Host ('=' * 60) -ForegroundColor DarkGray

    $soubory      = @(Get-ChildItem -LiteralPath $Adresar.FullName -File      -ErrorAction SilentlyContinue)
    $podadresare  = @(Get-ChildItem -LiteralPath $Adresar.FullName -Directory -ErrorAction SilentlyContinue |
                      Sort-Object Name)

    # Statistika souborů
    if ($soubory.Count -gt 0) {
        $mez = $soubory | Measure-Object -Property Length -Minimum -Maximum -Sum
        $nejmensi = ConvertTo-CitelnaVelikost $mez.Minimum
        $nejvetsi = ConvertTo-CitelnaVelikost $mez.Maximum
        $celkem   = ConvertTo-CitelnaVelikost $mez.Sum
    }
    else {
        $nejmensi = $nejvetsi = $celkem = '—'
    }

    Write-Host ('Počet souborů:     {0}' -f $soubory.Count)
    Write-Host ('Nejmenší soubor:   {0}' -f $nejmensi)
    Write-Host ('Největší soubor:   {0}' -f $nejvetsi)
    Write-Host ('Celková velikost:  {0}' -f $celkem) -ForegroundColor DarkGray
    Write-Host ''

    Write-Host ('Podadresáře ({0}):' -f $podadresare.Count) -ForegroundColor Cyan
    if ($podadresare.Count -eq 0) {
        Write-Host '  (žádné podadresáře)' -ForegroundColor DarkGray
    }
    else {
        for ($i = 0; $i -lt $podadresare.Count; $i++) {
            Write-Host ('  [{0,2}] {1}' -f ($i + 1), $podadresare[$i].Name)
        }
    }
    Write-Host ''

    return $podadresare
}

# --- Kontrola vstupní cesty -------------------------------------------------
if (-not (Test-Path -LiteralPath $Start -PathType Container)) {
    Write-Error "Adresář '$Start' neexistuje nebo to není složka."
    return
}

$aktualni = Get-Item -LiteralPath $Start -Force
$hlaska   = $null

# --- Hlavní smyčka ----------------------------------------------------------
while ($true) {
    $podadresare = Show-Obrazovka -Adresar $aktualni

    if ($hlaska) {
        Write-Host $hlaska -ForegroundColor Yellow
        $hlaska = $null
    }

    $volba = (Read-Host 'Zadej číslo / U (výš) / Q (konec)').Trim()

    switch -regex ($volba) {
        '^[Qq]$' {
            Write-Host 'Konec.' -ForegroundColor Green
            return
        }
        '^[Uu]$' {
            if ($null -ne $aktualni.Parent) {
                $aktualni = $aktualni.Parent
            }
            else {
                $hlaska = 'Už jsi v kořeni, výš to nejde.'
            }
        }
        '^\d+$' {
            $cislo = [int]$volba
            if ($cislo -ge 1 -and $cislo -le $podadresare.Count) {
                $aktualni = $podadresare[$cislo - 1]
            }
            else {
                $hlaska = "Mimo rozsah: zadej 1 až $($podadresare.Count)."
            }
        }
        default {
            $hlaska = "Neznámá volba '$volba'. Použij číslo, U nebo Q."
        }
    }
}
```

### Ověřený výstup (ukázka)

Spuštěno nad kořenem projektu, pak vstup do podadresáře `[1]` a návrat přes `U`:

```
Aktuální cesta: ...\scratch-2026-12-04-94677a
============================================================
Počet souborů:     1
Nejmenší soubor:   2,29 KB
Největší soubor:   2,29 KB
Celková velikost:  2,29 KB

Podadresáře (6):
  [ 1] prochazeni
  [ 2] ukol1
  [ 3] ukol2
  [ 4] ukol3
  [ 5] ukol4
  [ 6] ukol6

Zadej číslo / U (výš) / Q (konec): 1
```

Chybové stavy jsou ošetřené:
```
Zadej číslo / U (výš) / Q (konec): 99
Mimo rozsah: zadej 1 až 6.

Zadej číslo / U (výš) / Q (konec): xyz
Neznámá volba 'xyz'. Použij číslo, U nebo Q.
```
