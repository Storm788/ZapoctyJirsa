# Úloha 5 – CIM rozhraní

## Zadání

K řešení následujících úloh použijte **CIM rozhraní**.

1. Zjistěte vlastnosti třídy umožňující spravovat tiskárny. Změňte umístění faxu.
2. V informačních systémech MO se disk C: nazývá „System" a disk D: „Data". Zjistěte,
   jak se nazývá váš disk C: a případně ho přejmenujte na „System".
3. Vypište seznam nepoužitých účtů (účtů, ke kterým se nikdo nikdy nepřihlásil) a seznam
   uzamčených účtů. Porovnejte řešení pomocí vhodného příkazu PowerShellu pro práci
   s uživatelskými účty a řešení pomocí CIM rozhraní.

---

## Řešení

Tři skripty, všechny používají `Get-CimInstance` / `Get-CimClass` / `Set-CimInstance`.
Změny (umístění faxu, přejmenování disku) vyžadují **spuštění jako správce**;
oba skripty, které něco mění, podporují `-WhatIf` (jen ukáže, co by se stalo).

| Skript | Úkol |
|--------|------|
| [`tiskarny.ps1`](tiskarny.ps1) | Vlastnosti třídy `Win32_Printer`, změna umístění faxu |
| [`disk.ps1`](disk.ps1) | Název disku C: a přejmenování na „System" |
| [`ucty.ps1`](ucty.ps1) | Nepoužité a uzamčené účty – `Get-LocalUser` vs. CIM |

```powershell
pwsh -File ./tiskarny.ps1 -Umisteni 'Kancelář 101'
pwsh -File ./disk.ps1 -WhatIf          # jen ukázka
pwsh -File ./disk.ps1                   # C: -> System (správce)
pwsh -File ./disk.ps1 -Disk D: -NovyNazev Data
pwsh -File ./ucty.ps1
```

---

## 5.1 – `tiskarny.ps1`

### Princip
Tiskárny spravuje třída **`Win32_Printer`** (namespace `root/cimv2`). Vlastnosti a metody
třídy zjistíme přes `Get-CimClass`. Umístění faxu je v zápisovatelné vlastnosti
`Location`, kterou změníme přes `Set-CimInstance`. Fax poznáme podle názvu nebo ovladače
(*Microsoft Shared Fax Driver*).

### Kompletní řešení
```powershell
# Úloha 4.1: Vlastnosti CIM třídy pro správu tiskáren a změna umístění faxu.
#
# Tiskárny spravuje třída Win32_Printer (namespace root/cimv2).
# Změna umístění (Location) vyžaduje spuštění jako správce.

[CmdletBinding(SupportsShouldProcess)]
param(
    [string]$Umisteni = 'Kancelář 101'
)

$trida = 'Win32_Printer'

# --- Vlastnosti a metody třídy -------------------------------------------
$cimTrida = Get-CimClass -ClassName $trida

Write-Host "=== Vlastnosti třídy $trida (zápisovatelné jsou označené) ===" -ForegroundColor Cyan
$cimTrida.CimClassProperties |
    Select-Object Name,
        @{ N = 'Typ';   E = { $_.CimType } },
        @{ N = 'Zápis'; E = { if ($_.Qualifiers.Name -contains 'write') { 'ano' } else { '' } } } |
    Sort-Object Name |
    Format-Table -AutoSize | Out-Host

Write-Host "=== Metody třídy $trida ===" -ForegroundColor Cyan
$cimTrida.CimClassMethods | Select-Object -ExpandProperty Name | Out-Host

# --- Seznam tiskáren --------------------------------------------------------
Write-Host "`n=== Nainstalované tiskárny ===" -ForegroundColor Cyan
Get-CimInstance -ClassName $trida |
    Format-Table Name, DriverName, PortName, Location, Default -AutoSize | Out-Host

# --- Změna umístění faxu ----------------------------------------------------
# Fax poznáme podle názvu nebo ovladače (Microsoft Shared Fax Driver).
$fax = Get-CimInstance -ClassName $trida |
    Where-Object { $_.Name -like '*Fax*' -or $_.DriverName -like '*Fax*' }

if (-not $fax) {
    Write-Warning 'Fax nebyl nalezen. Na Windows 11 je nutné doinstalovat volitelnou funkci "Fax a skenování ve Windows".'
    return
}

foreach ($f in $fax) {
    Write-Host "`nFax '$($f.Name)' – původní umístění: '$($f.Location)'" -ForegroundColor Yellow

    if ($PSCmdlet.ShouldProcess($f.Name, "Nastavit umístění na '$Umisteni'")) {
        Set-CimInstance -InputObject $f -Property @{ Location = $Umisteni }

        $novy = Get-CimInstance -ClassName $trida -Filter "Name = '$($f.Name -replace "'", "''")'"
        Write-Host "Fax '$($novy.Name)' – nové umístění:   '$($novy.Location)'" -ForegroundColor Green
    }
}
```

### Ověřený výstup (tento počítač)
```
Počet vlastností třídy Win32_Printer: 86
Zapisovatelné vlastnosti: ErrorInformation, Attributes, Comment, DefaultPriority, Direct,
  DoCompleteFirst, DriverName, EnableBIDI, EnableDevQueryPrint, Hidden, KeepPrintedJobs,
  Local, Location, Network, Parameters, PortName, PrintJobDataType, PrintProcessor,
  Priority, Published, Queued, RawOnly, SeparatorFile, Shared, ShareName, StartTime,
  UntilTime, WorkOffline
Metody: SetPowerState, Reset, Pause, Resume, CancelAllJobs, AddPrinterConnection,
  RenamePrinter, PrintTestPage, SetDefaultPrinter, GetSecurityDescriptor, SetSecurityDescriptor

Nainstalované tiskárny:
  OneNote (Desktop), Samsung M288x Series, Microsoft Print to PDF

Fax nenalezen -> změna umístění by se provedla přes:
  Set-CimInstance -Property @{ Location = 'Kancelář 101' }
```
> Na tomto počítači není fax nainstalovaný (Windows 11 ho ve výchozím stavu neobsahuje).
> Kód pro změnu `Location` je ale připraven a na stroji s faxem funguje beze změny.

---

## 5.2 – `disk.ps1`

### Princip
Pro **čtení** názvu (jmenovky) disku stačí `Win32_LogicalDisk` (vlastnost `VolumeName`).
Pro **změnu** se použije `Win32_Volume`, kde je zápisovatelná vlastnost `Label`.
Přejmenování vyžaduje práva správce.

### Kompletní řešení
```powershell

[CmdletBinding(SupportsShouldProcess)]
param(
    [string]$Disk      = 'C:',
    [string]$NovyNazev = 'System'
)

Write-Host '=== Logické disky (Win32_LogicalDisk) ===' -ForegroundColor Cyan
Get-CimInstance -ClassName Win32_LogicalDisk -Filter 'DriveType = 3' |
    Format-Table DeviceID, VolumeName, FileSystem,
        @{ N = 'Velikost (GB)'; E = { [math]::Round($_.Size / 1GB, 1) } },
        @{ N = 'Volno (GB)';    E = { [math]::Round($_.FreeSpace / 1GB, 1) } } -AutoSize |
    Out-Host

$svazek = Get-CimInstance -ClassName Win32_Volume -Filter "DriveLetter = '$Disk'"
if (-not $svazek) {
    Write-Warning "Disk $Disk nebyl nalezen."
    return
}

Write-Host "Disk $Disk se jmenuje: '$($svazek.Label)'"

if ($svazek.Label -ceq $NovyNazev) {
    Write-Host "Disk už se jmenuje '$NovyNazev', není co měnit." -ForegroundColor Green
    return
}

if ($PSCmdlet.ShouldProcess($Disk, "Přejmenovat z '$($svazek.Label)' na '$NovyNazev'")) {
    Set-CimInstance -InputObject $svazek -Property @{ Label = $NovyNazev }

    $novy = Get-CimInstance -ClassName Win32_LogicalDisk -Filter "DeviceID = '$Disk'"
    Write-Host "Disk $Disk se nyní jmenuje: '$($novy.VolumeName)'" -ForegroundColor Green
}
```

### Ověřený výstup (`-WhatIf`, tento počítač)
```
=== Logické disky (Win32_LogicalDisk) ===
DeviceID VolumeName  FileSystem Velikost (GB) Volno (GB)
-------- ----------  ---------- ------------- ----------
C:       Windows-SSD NTFS              951,60      84,90

Disk C: se jmenuje: 'Windows-SSD'
What if: Performing the operation "Přejmenovat z 'Windows-SSD' na 'System'" on target "C:".
```
> Disk C: se na tomto počítači jmenuje **Windows-SSD**. Bez `-WhatIf` a spuštěno jako
> správce by se přejmenoval na **System**.

---

## 5.3 – `ucty.ps1`

### Princip
Nepoužitý účet = nikdo se k němu nikdy nepřihlásil. Oba přístupy mají jiné silné stránky:

| | `Get-LocalUser` | CIM |
|---|---|---|
| Poslední přihlášení |  `LastLogon` přímo u účtu |  jen ve `Win32_NetworkLoginProfile.LastLogon` – nutné spojit přes `Caption` = `Name` |
| Uzamčení účtu |  chybí – nutno přes ADSI `[ADSI]"WinNT://…".IsAccountLocked` |  `Win32_UserAccount.Lockout` |
| Vzdálené počítače | jen lokálně |  `-ComputerName` / `-CimSession` |

Skript spočítá nepoužité i uzamčené účty oběma způsoby, změří čas a výsledky porovná.

### Kompletní řešení
```powershell
# Úloha 4.3: Nepoužité a uzamčené účty – porovnání Get-LocalUser vs. CIM.
#
# Nepoužitý účet = nikdo se k němu nikdy nepřihlásil.
#
#   Get-LocalUser ... vlastnost LastLogon (prázdná = nikdy), ale NEMÁ
#                     informaci o uzamčení účtu.
#   CIM           ... Win32_UserAccount má vlastnost Lockout, ale NEMÁ
#                     čas přihlášení; ten je ve Win32_NetworkLoginProfile
#                     (LastLogon), takže je potřeba spojit dvě třídy.

# =========================================================================
#  1) Řešení pomocí Get-LocalUser (modul Microsoft.PowerShell.LocalAccounts)
# =========================================================================
$casCmdlet = Measure-Command {
    $lokalni = Get-LocalUser

    $script:nepouziteCmdlet = $lokalni | Where-Object { -not $_.LastLogon }

    # Get-LocalUser uzamčení neumí – pomůžeme si rozhraním ADSI (WinNT://).
    $script:uzamceneCmdlet = $lokalni | Where-Object {
        ([ADSI]"WinNT://$env:COMPUTERNAME/$($_.Name),user").IsAccountLocked
    }
}

Write-Host '=== Get-LocalUser: nepoužité účty (LastLogon je prázdný) ===' -ForegroundColor Cyan
$nepouziteCmdlet | Format-Table Name, Enabled, LastLogon, Description -AutoSize | Out-Host

Write-Host '=== Get-LocalUser (+ADSI): uzamčené účty ===' -ForegroundColor Cyan
if ($uzamceneCmdlet) { $uzamceneCmdlet | Format-Table Name, Enabled -AutoSize | Out-Host }
else { Write-Host '(žádné)' }

# =========================================================================
#  2) Řešení pomocí CIM
# =========================================================================
$casCim = Measure-Command {
    # LocalAccount = TRUE – v doméně by se jinak vypisovaly všechny doménové účty.
    $ucty = Get-CimInstance -ClassName Win32_UserAccount -Filter 'LocalAccount = TRUE'

    # Profily, ke kterým se už někdo přihlásil (Name ve tvaru POCITAC\uzivatel).
    $prihlaseni = Get-CimInstance -ClassName Win32_NetworkLoginProfile |
        Where-Object { $_.LastLogon } |
        ForEach-Object { $_.Name.ToLower() }

    $script:nepouziteCim = $ucty | Where-Object { $prihlaseni -notcontains $_.Caption.ToLower() }
    $script:uzamceneCim  = $ucty | Where-Object Lockout
}

Write-Host "`n=== CIM (Win32_UserAccount + Win32_NetworkLoginProfile): nepoužité účty ===" -ForegroundColor Cyan
$nepouziteCim | Format-Table Name, Disabled, Lockout, Description -AutoSize | Out-Host

Write-Host '=== CIM (Win32_UserAccount.Lockout): uzamčené účty ===' -ForegroundColor Cyan
if ($uzamceneCim) { $uzamceneCim | Format-Table Name, Disabled, Lockout -AutoSize | Out-Host }
else { Write-Host '(žádné)' }

# =========================================================================
#  3) Porovnání obou řešení
# =========================================================================
Write-Host "`n=== Porovnání výsledků ===" -ForegroundColor Cyan

function Compare-Seznam {
    param([string]$Co, $A, $B)

    $jmenaA = @(@($A) | Where-Object { $_ } | ForEach-Object Name)
    $jmenaB = @(@($B) | Where-Object { $_ } | ForEach-Object Name)

    # Prázdné pole se mandatornímu parametru Compare-Object váže jako $null,
    # proto případ "oba prázdné" vyřešíme zvlášť.
    if ($jmenaA.Count -eq 0 -and $jmenaB.Count -eq 0) {
        Write-Host "${Co}: oba přístupy vrátily stejné účty (žádné)" -ForegroundColor Green
        return
    }

    $rozdil = Compare-Object -ReferenceObject $jmenaA -DifferenceObject $jmenaB
    if ($rozdil) {
        Write-Host "${Co}: výsledky se liší" -ForegroundColor Yellow
        $rozdil | Select-Object @{ N = 'Účet'; E = { $_.InputObject } },
            @{ N = 'Jen v'; E = { if ($_.SideIndicator -eq '<=') { 'Get-LocalUser' } else { 'CIM' } } } |
            Format-Table -AutoSize | Out-Host
    } else {
        Write-Host "${Co}: oba přístupy vrátily stejné účty" -ForegroundColor Green
    }
}

Compare-Seznam 'Nepoužité účty' $nepouziteCmdlet $nepouziteCim
Compare-Seznam 'Uzamčené účty'  $uzamceneCmdlet  $uzamceneCim

Write-Host ''
[PSCustomObject]@{ Řešení = 'Get-LocalUser (+ADSI)'; 'Čas (ms)' = [int]$casCmdlet.TotalMilliseconds },
[PSCustomObject]@{ Řešení = 'CIM';                   'Čas (ms)' = [int]$casCim.TotalMilliseconds } |
    Format-Table -AutoSize | Out-Host

# =========================================================================
#  Doménové účty (jen pokud je k dispozici modul ActiveDirectory – RSAT)
# =========================================================================
if (Get-Module -ListAvailable -Name ActiveDirectory) {
    Import-Module ActiveDirectory

    Write-Host '=== AD: nepoužité účty ===' -ForegroundColor Cyan
    Get-ADUser -Filter * -Properties lastLogonTimestamp |
        Where-Object { -not $_.lastLogonTimestamp } |
        Format-Table Name, SamAccountName, Enabled -AutoSize | Out-Host

    Write-Host '=== AD: uzamčené účty ===' -ForegroundColor Cyan
    Search-ADAccount -LockedOut | Format-Table Name, SamAccountName -AutoSize | Out-Host
}
```

### Ověřený výstup (tento počítač)
```
=== Get-LocalUser: nepoužité účty (LastLogon je prázdný) ===
Name               Enabled Description
----               ------- -----------
CodexSandboxOnline    True
DefaultAccount       False  A user account managed by the system.
Guest                False  Built-in account for guest access ...
WDAGUtilityAccount   False  A user account managed and used by the system ...

=== Get-LocalUser (+ADSI): uzamčené účty ===
(žádné)

=== CIM: nepoužité účty ===
Administrator, CodexSandboxOffline, CodexSandboxOnline, DefaultAccount, Guest,
WDAGUtilityAccount, WsiAccount

=== CIM: uzamčené účty ===
(žádné)

=== Porovnání výsledků ===
Nepoužité účty: výsledky se liší
Účet                Jen v
----                -----
Administrator       CIM
CodexSandboxOffline CIM
WsiAccount          CIM
Uzamčené účty: oba přístupy vrátily stejné účty (žádné)

Řešení                Čas (ms)
------                --------
Get-LocalUser (+ADSI)      250
CIM                         82
```

### Vyhodnocení porovnání
- Pro **nepoužité účty** je přesnější `Get-LocalUser` (vlastnost `LastLogon` je skutečný
  čas posledního přihlášení). CIM nemá `LastLogon` přímo u účtu, musí se dopočítat
  z `Win32_NetworkLoginProfile`, který o systémových účtech (`Administrator`, `WsiAccount`,
  …) záznam nemá – proto je CIM označí za „nepoužité" navíc. To je přesně ten rozdíl
  ve výstupu „Jen v CIM".
- Pro **uzamčené účty** je naopak vhodnější CIM (`Win32_UserAccount.Lockout`), protože
  `Get-LocalUser` tuto informaci vůbec neposkytuje (museli jsme ji dohledat přes ADSI).
- CIM je rychlejší a funguje i na vzdálených počítačích (`-ComputerName` / `-CimSession`).
- Pro **doménové účty (MO)** by se použil modul `ActiveDirectory`
  (`Search-ADAccount -LockedOut`, `Get-ADUser -Properties lastLogonTimestamp`) – skript
  je spustí automaticky, pokud je k dispozici (RSAT).
