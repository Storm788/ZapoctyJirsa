# Úloha 6 – PowerShell providery

## Zadání

**PowerShell providers**

1. Vytvořte skript, který vypíše co nejpodrobnější seznam nainstalovaného softwaru ve
   Windows. Najděte alespoň **3 různé zdroje** informací o instalovaném softwaru, ale
   **nepoužívejte rozhraní WMI/CIM**. Veškerý nalezený software spojte do jednoho seznamu,
   ze kterého odstraníte duplicity.
2. Zjistěte, zda je před přihlášením uživatele zapnuta klávesa **NumLock**. Pokud není,
   tak proveďte potřebnou změnu.

---

## Řešení


```powershell
pwsh -File ./software.ps1
pwsh -File ./software.ps1 -CsvSoubor software.csv   # i export do CSV
pwsh -File ./numlock.ps1 -WhatIf                     # jen zjistí stav
pwsh -File ./numlock.ps1                             # zapne (jako správce)
```

---

## 6.1 – `software.ps1`

### Princip
Zadání zakazuje WMI/CIM, proto se čerpá výhradně z **PowerShell providerů Registry
a FileSystem** (+ modul Appx). Použity jsou **4 zdroje**:

| # | Zdroj | Provider / příkaz | Co poskytuje |
|---|-------|-------------------|--------------|
| 1 | Klíče `…\CurrentVersion\Uninstall` v `HKLM` (64bit), `HKLM\…\WOW6432Node` (32bit) a `HKCU` | **Registry** (`Get-ChildItem`, `Get-ItemProperty`) | název, verze, vydavatel, datum instalace, umístění, velikost, odinstalace |
| 2 | `HKLM:\SOFTWARE\Classes\Installer\Products`, `HKCU:\…\Installer\Products` | **Registry** | MSI produkty Windows Installeru (verze zakódovaná v DWORD) |
| 3 | Aplikace z Microsoft Store | `Get-AppxPackage` | název balíčku, verze, vydavatel, architektura, umístění |
| 4 | Zástupci `.lnk` v nabídce Start (všichni uživatelé + aktuální) | **FileSystem** (`Get-ChildItem`) + `VersionInfo` cílového `.exe` | produkt, verze, firma, složka programu |

**Odstranění duplicit** probíhá ve dvou krocích:
1. Záznamy z registru (1, 2) se slučují podle **přesného** názvu (bez ohledu na velikost
   písmen a interpunkci) – různé verze/architektury (např. *VC++ x86* a *x64*) zůstanou
   samostatně.
2. Appx a zástupci ze Start menu mají jiné názvy (bez verze, bez `(x64)`), proto se
   přiřazují podle **volného** klíče (`Get-KlicNazvu`, ze kterého se odstraní verze
   a architektura). Co se nepřiřadí, přidá se jako nová položka.

Při sloučení se u každé vlastnosti vezme první vyplněná hodnota (přednost má Uninstall).
Ve sloupci `Zdroje` je vidět, kde všude byl software nalezen.

### Kompletní řešení
```powershell

[CmdletBinding()]
param(
    [string]$CsvSoubor   # volitelně uloží výsledek do CSV
)

# -------------------------------------------------------------------------
# Pomocné funkce
# -------------------------------------------------------------------------

# Normalizace názvu pro hledání duplicit: malá písmena, bez verze,
# bez architektury/jazyka v závorkách, bez interpunkce.
function Get-KlicNazvu {
    param([string]$Nazev)

    $n = $Nazev.ToLowerInvariant()
    $n = $n -replace '\((x64|x86|64-bit|32-bit|64bit|32bit|amd64|arm64)[^)]*\)', ''
    $n = $n -replace '\b(x64|x86|amd64|arm64|64-bit|32-bit)\b', ''
    $n = $n -replace '\bv?\d+(\.\d+)+\b', ''          # čísla verzí 1.2.3
    $n = $n -replace '[^\p{L}\p{Nd}]+', ' '
    return $n.Trim()
}

function New-Polozka {
    param($Nazev, $Verze, $Vydavatel, $Datum, $Umisteni, $VelikostMB, $Architektura, $Zdroj, $Odinstalace)
    [PSCustomObject]@{
        Nazev         = $Nazev
        Verze         = $Verze
        Vydavatel     = $Vydavatel
        Nainstalovano = $Datum
        Umisteni      = $Umisteni
        VelikostMB    = $VelikostMB
        Architektura  = $Architektura
        Odinstalace   = $Odinstalace
        Zdroj         = $Zdroj
    }
}

function ConvertFrom-RegDatum {
    param([string]$Text)
    # Některé instalátory zapisují neplatné datum (např. 20243315) – proto TryParseExact.
    $datum = [datetime]::MinValue
    if ($Text -match '^\d{8}$' -and
        [datetime]::TryParseExact($Text, 'yyyyMMdd', $null, [Globalization.DateTimeStyles]::None, [ref]$datum)) {
        return $datum
    }
    return $null
}

$vsechno = [System.Collections.Generic.List[object]]::new()

# -------------------------------------------------------------------------
# 1) Registry: Uninstall
# -------------------------------------------------------------------------
$uninstallKlice = @(
    @{ Cesta = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall';             Arch = '64-bit' }
    @{ Cesta = 'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall'; Arch = '32-bit' }
    @{ Cesta = 'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall';             Arch = 'uživatel' }
)

foreach ($k in $uninstallKlice) {
    if (-not (Test-Path $k.Cesta)) { continue }

    Get-ChildItem -Path $k.Cesta -ErrorAction SilentlyContinue |
        Get-ItemProperty -ErrorAction SilentlyContinue |
        Where-Object { $_.DisplayName -and -not $_.ParentKeyName } |   # bez aktualizací (KB)
        ForEach-Object {
            $vsechno.Add((New-Polozka `
                -Nazev        $_.DisplayName `
                -Verze        $_.DisplayVersion `
                -Vydavatel    $_.Publisher `
                -Datum        (ConvertFrom-RegDatum $_.InstallDate) `
                -Umisteni     $_.InstallLocation `
                -VelikostMB   $(if ($_.EstimatedSize) { [math]::Round($_.EstimatedSize / 1KB, 1) }) `
                -Architektura $k.Arch `
                -Odinstalace  $_.UninstallString `
                -Zdroj        'Registry-Uninstall'))
        }
}

# -------------------------------------------------------------------------
# 2) Registry: Windows Installer (MSI) produkty
# -------------------------------------------------------------------------
$msiKlice = 'HKLM:\SOFTWARE\Classes\Installer\Products',
            'HKCU:\SOFTWARE\Microsoft\Installer\Products'

foreach ($cesta in $msiKlice) {
    if (-not (Test-Path $cesta)) { continue }

    Get-ChildItem -Path $cesta -ErrorAction SilentlyContinue |
        Get-ItemProperty -ErrorAction SilentlyContinue |
        Where-Object ProductName |
        ForEach-Object {
            # Verze je uložena jako DWORD: major.minor.build (8b.8b.16b)
            $verze = $null
            if ($null -ne $_.Version) {
                $v = [uint32]$_.Version
                $verze = '{0}.{1}.{2}' -f ($v -shr 24), (($v -shr 16) -band 0xFF), ($v -band 0xFFFF)
            }
            $vsechno.Add((New-Polozka -Nazev $_.ProductName -Verze $verze -Zdroj 'Registry-MSI'))
        }
}

# -------------------------------------------------------------------------
# 3) Appx – aplikace z Microsoft Store
# -------------------------------------------------------------------------
try {
    try   { Import-Module Appx -ErrorAction Stop }
    catch { Import-Module Appx -UseWindowsPowerShell -ErrorAction Stop -WarningAction SilentlyContinue }

    Get-AppxPackage -PackageTypeFilter Main |
        Where-Object { -not $_.IsFramework -and $_.SignatureKind -ne 'System' } |
        ForEach-Object {
            # Vydavatel je ve tvaru "CN=Microsoft Corporation, O=..., ..."
            $vydavatel = if ($_.Publisher -match 'CN=([^,]+)') { $Matches[1] } else { $_.Publisher }
            $vsechno.Add((New-Polozka `
                -Nazev        $_.Name `
                -Verze        $_.Version `
                -Vydavatel    $vydavatel `
                -Umisteni     $_.InstallLocation `
                -Architektura $_.Architecture `
                -Zdroj        'Appx'))
        }
}
catch {
    Write-Warning "Appx balíčky nelze načíst: $($_.Exception.Message)"
}

# -------------------------------------------------------------------------
# 4) FileSystem – zástupci v nabídce Start
# -------------------------------------------------------------------------
$startMenu = "$env:ProgramData\Microsoft\Windows\Start Menu\Programs",
             "$env:APPDATA\Microsoft\Windows\Start Menu\Programs"

# Zástupci, kteří nejsou samotnou aplikací
$sum = 'uninstall|odinstal|readme|read me|help|nápověda|manual|website|web site|license|licence|release notes'

$shell = New-Object -ComObject WScript.Shell

Get-ChildItem -Path $startMenu -Filter *.lnk -Recurse -ErrorAction SilentlyContinue |
    Where-Object { $_.BaseName -notmatch $sum } |
    ForEach-Object {
        $cil = $shell.CreateShortcut($_.FullName).TargetPath
        if (-not $cil -or $cil -notlike '*.exe' -or -not (Test-Path -LiteralPath $cil)) { return }

        $info = (Get-Item -LiteralPath $cil).VersionInfo
        $vsechno.Add((New-Polozka `
            -Nazev     $(if ($info.ProductName) { $info.ProductName } else { $_.BaseName }) `
            -Verze     $info.ProductVersion `
            -Vydavatel $info.CompanyName `
            -Datum     (Get-Item -LiteralPath $cil).CreationTime.Date `
            -Umisteni  (Split-Path $cil) `
            -Zdroj     'StartMenu'))
    }


$poradi = @{ 'Registry-Uninstall' = 0; 'Registry-MSI' = 1; 'Appx' = 2; 'StartMenu' = 3 }
$vlastnosti = 'Nazev', 'Verze', 'Vydavatel', 'Nainstalovano', 'Umisteni', 'VelikostMB', 'Architektura', 'Odinstalace'

function Get-PresnyKlic {
    param([string]$Nazev)
    return ($Nazev.ToLowerInvariant() -replace '[^\p{L}\p{Nd}]+', ' ').Trim()
}

function Merge-Polozky {
    param($Polozky)

    $polozky = $Polozky | Sort-Object { $poradi[$_.Zdroj] }
    $vysledek = [ordered]@{}
    foreach ($p in $vlastnosti) {
        $vysledek[$p] = $polozky.$p | Where-Object { $_ } | Select-Object -First 1
    }
    $vysledek['Zdroje'] = ($polozky.Zdroj | Select-Object -Unique) -join ', '
    return [PSCustomObject]$vysledek
}

# Krok 1
$seznam = [System.Collections.Generic.List[object]]::new()
$vsechno |
    Where-Object { $_.Zdroj -like 'Registry-*' -and (Get-PresnyKlic $_.Nazev) } |
    Group-Object { Get-PresnyKlic $_.Nazev } |
    ForEach-Object { $seznam.Add((Merge-Polozky $_.Group)) }

$index = @{}
foreach ($z in $seznam) {
    $k = Get-KlicNazvu $z.Nazev
    if (-not $index.ContainsKey($k)) { $index[$k] = [System.Collections.Generic.List[object]]::new() }
    $index[$k].Add($z)
}

# Krok 2
$vsechno |
    Where-Object { $_.Zdroj -notlike 'Registry-*' -and (Get-KlicNazvu $_.Nazev) } |
    Group-Object { Get-KlicNazvu $_.Nazev } |
    ForEach-Object {
        $nova = Merge-Polozky $_.Group

        if ($index.ContainsKey($_.Name)) {
            foreach ($z in $index[$_.Name]) {
                $z.Zdroje = (($z.Zdroje -split ', ') + ($nova.Zdroje -split ', ') | Select-Object -Unique) -join ', '
                foreach ($p in $vlastnosti) {
                    if (-not $z.$p -and $nova.$p) { $z.$p = $nova.$p }
                }
            }
        }
        else {
            $seznam.Add($nova)
        }
    }

$seznam = $seznam | Sort-Object Nazev

# -------------------------------------------------------------------------
# Výstup
# -------------------------------------------------------------------------
Write-Host '=== Počet záznamů podle zdroje (před sloučením) ===' -ForegroundColor Cyan
$vsechno | Group-Object Zdroj | Format-Table Name, Count -AutoSize | Out-Host

Write-Host ("Celkem nalezeno: {0}, po odstranění duplicit: {1}" -f $vsechno.Count, @($seznam).Count) -ForegroundColor Green

$seznam | Format-Table Nazev, Verze, Vydavatel, Nainstalovano, VelikostMB, Architektura, Zdroje -AutoSize -Wrap | Out-Host

if ($CsvSoubor) {
    $seznam | Export-Csv -Path $CsvSoubor -NoTypeInformation -Encoding utf8
    Write-Host "Uloženo do: $CsvSoubor" -ForegroundColor Green
}
```

### Ověřený výstup (tento počítač)
```
=== Počet záznamů podle zdroje (před sloučením) ===
Name               Count
----               -----
Appx                  90
Registry-MSI         281
Registry-Uninstall   372
StartMenu            106

Celkem nalezeno: 849, po odstranění duplicit: 467
```
> Skript použil **4 různé zdroje** bez WMI/CIM, spojil **849 záznamů** a po sloučení
> duplicit zůstalo **467 položek**. Při zadání `-CsvSoubor` se celý seznam uloží do CSV.

---

## 6.2 – `numlock.ps1`

### Princip
Stav kláves na přihlašovací obrazovce (tedy **před přihlášením uživatele**) určuje hodnota
`HKEY_USERS\.DEFAULT\Control Panel\Keyboard\InitialKeyboardIndicators`. Je to **bitová
maska**: 1 = CapsLock, **2 = NumLock**, 4 = ScrollLock. Windows 10/11 k ní často přidávají
bit `0x80000000`, proto se testuje jen bit 2 a zbytek hodnoty se zachová
(např. `2147483648` → `2147483650`).

PowerShell pro `HKEY_USERS` nemá výchozí jednotku, takže si ji skript vytvoří přes
**Registry provider** (`New-PSDrive`). Zápis vyžaduje práva správce.

### Kompletní řešení
```powershell
[CmdletBinding(SupportsShouldProcess)]
param()

$NUMLOCK = 2

if (-not (Get-PSDrive -Name HKU -ErrorAction SilentlyContinue)) {
    New-PSDrive -Name HKU -PSProvider Registry -Root HKEY_USERS | Out-Null
}

$cesta = 'HKU:\.DEFAULT\Control Panel\Keyboard'
$nazev = 'InitialKeyboardIndicators'

function Get-Indikatory {
    param([string]$Cesta)
    $text = (Get-ItemProperty -Path $Cesta -Name $nazev -ErrorAction SilentlyContinue).$nazev
    if ($null -eq $text) { return [uint32]0 }
    return [uint32]$text
}

$hodnota = Get-Indikatory $cesta
$zapnuto = ($hodnota -band $NUMLOCK) -ne 0

Write-Host ("Před přihlášením (.DEFAULT): {0} = {1} (0x{1:X8})" -f $nazev, $hodnota)

# Pro informaci i aktuální uživatel (platí po jeho přihlášení)
$uzivatel = Get-Indikatory 'HKCU:\Control Panel\Keyboard'
Write-Host ("Aktuální uživatel (HKCU):     {0} = {1} (0x{1:X8})" -f $nazev, $uzivatel)

if ($zapnuto) {
    Write-Host 'NumLock je před přihlášením ZAPNUTÝ, není co měnit.' -ForegroundColor Green
    return
}

Write-Host 'NumLock je před přihlášením VYPNUTÝ.' -ForegroundColor Yellow

$nova = $hodnota -bor $NUMLOCK
if ($PSCmdlet.ShouldProcess("$cesta\$nazev", "Nastavit na $nova")) {
    # Hodnota je v registru uložena jako řetězec (REG_SZ)
    Set-ItemProperty -Path $cesta -Name $nazev -Value ([string]$nova) -Type String

    $kontrola = Get-Indikatory $cesta
    Write-Host ("NumLock zapnut: {0} = {1} (0x{1:X8})" -f $nazev, $kontrola) -ForegroundColor Green
    Write-Host 'Projeví se po odhlášení / restartu. Pokud ne, vypněte "Rychlé spuštění" (Fast Startup).'
}
```

### Ověřený výstup (`-WhatIf`, tento počítač)
```
Před přihlášením (.DEFAULT): InitialKeyboardIndicators = 0 (0x00000000)
Aktuální uživatel (HKCU):     InitialKeyboardIndicators = 2 (0x00000002)
NumLock je před přihlášením VYPNUTÝ.
What if: Performing the operation "Nastavit na 2" on target
         "HKU:\.DEFAULT\Control Panel\Keyboard\InitialKeyboardIndicators".
```
> Na tomto počítači je NumLock před přihlášením **vypnutý** (`.DEFAULT` = 0), zatímco
> aktuální uživatel ho zapnutý má (`HKCU` = 2). Bez `-WhatIf` a spuštěno jako správce
> by skript nastavil `.DEFAULT` na 2 a NumLock by byl zapnutý už na přihlašovací obrazovce.
> Změna se projeví po odhlášení/restartu; pokud ne, je třeba vypnout *Rychlé spuštění*
> (Fast Startup).
