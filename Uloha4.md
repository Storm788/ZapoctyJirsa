# Úloha 3 – Práce s řetězci v PowerShellu

## Zadání

**Práce s řetězci v Powershellu**

1. Vytvořte program v PowerShellu, který ověří, že zadaný text je palindrom. K testu
   použijte např. „Jelenovi pivo nelej", „Kobyla má malý bok", „Kupředu udeř puk",
   „Dal kopat Ota poklad", „Toto není palindrom".
2. Vytvořte program, kterému v terminálu předám text, a on mi vypíše počet znaků textu
   s mezerami i bez mezer, počet samohlásek a počet slov.
   (K testu použijte následující text: „Lewis Powell působil jako právník specializující
   se na tabákový průmysl ve společnosti Philip Morris. Byl pověřen, aby pro Americkou
   obchodní komoru vypracoval důvěrný dokument s cílem obnovit a rozšířit vliv korporací."
   Měl by mít **31 slov, 77 samohlásek, 219 znaků**.)

---

## Řešení

| Skript | Úkol |
|--------|------|
| [`palindrom.ps1`](palindrom.ps1) | Ověří, zda je zadaný text palindrom |
| [`text-statistiky.ps1`](text-statistiky.ps1) | Počet znaků (s mezerami i bez), samohlásek a slov |

```powershell
# Úloha 3.1: Ověření, zda je zadaný text palindrom.
# Palindrom = text, který se čte stejně zepředu i zezadu (bez ohledu na
# velikost písmen, mezery, interpunkci a diakritiku).

param(
    [string]$Text
)

# Odstranění diakritiky (á -> a, ř -> r, ě -> e …) pomocí Unicode normalizace.
function Remove-Diakritika {
    param([string]$Vstup)

    $normalizovany = $Vstup.Normalize([Text.NormalizationForm]::FormD)
    $sb = [System.Text.StringBuilder]::new()

    foreach ($znak in $normalizovany.ToCharArray()) {
        $kategorie = [Globalization.CharUnicodeInfo]::GetUnicodeCategory($znak)
        if ($kategorie -ne [Globalization.UnicodeCategory]::NonSpacingMark) {
            [void]$sb.Append($znak)
        }
    }
    return $sb.ToString().Normalize([Text.NormalizationForm]::FormC)
}

# Normalizace: malá písmena, bez diakritiky, jen písmena a číslice.
function Get-NormalizovanyText {
    param([string]$Vstup)
    $bezDiakritiky = Remove-Diakritika $Vstup
    return ($bezDiakritiky.ToLower() -replace '[^\p{L}\p{Nd}]', '')
}

function Test-Palindrom {
    param([string]$Vstup)

    $cisty = Get-NormalizovanyText $Vstup
    $znaky = $cisty.ToCharArray()
    [array]::Reverse($znaky)
    $obraceny = -join $znaky
    return ($cisty -eq $obraceny)
}

function Show-Vysledek {
    param([string]$Vstup)

    $cisty       = Get-NormalizovanyText $Vstup
    $jePalindrom = Test-Palindrom $Vstup

    if ($jePalindrom) {
        Write-Host ("  [ANO] '{0}' je palindrom." -f $Vstup) -ForegroundColor Green
    } else {
        Write-Host ("  [NE]  '{0}' NENÍ palindrom." -f $Vstup) -ForegroundColor Red
    }
    Write-Host ("        normalizovaně: {0}" -f $cisty) -ForegroundColor DarkGray
}

# --- Pokud byl text předán parametrem, otestuj jen ten ---
if ($PSBoundParameters.ContainsKey('Text')) {
    Show-Vysledek $Text
    return
}

# --- Testovací příklady ze zadání ---
$testy = @(
    'Jelenovi pivo nelej',
    'Kobyla má malý bok',
    'Kupředu udeř puk',
    'Dal kopat Ota poklad',
    'Toto není palindrom'   # protipříklad
)

Write-Host '=== Testovací příklady ===' -ForegroundColor Cyan
foreach ($t in $testy) {
    Show-Vysledek $t
}

# --- Interaktivní zadání od uživatele ---
Write-Host ''
$zadany = Read-Host 'Zadejte vlastní text (Enter přeskočí)'
while (-not [string]::IsNullOrWhiteSpace($zadany)) {
    Write-Host ''
    Show-Vysledek $zadany
    Write-Host ''
    $zadany = Read-Host 'Zadejte další text (Enter ukončí)'
}
Write-Host 'Hotovo.' -ForegroundColor Cyan

```

---

## 3.1 – `palindrom.ps1`

### Zadání
Ověřit, že zadaný text je palindrom. Test: „Jelenovi pivo nelej", „Kobyla má malý bok",
„Kupředu udeř puk", „Dal kopat Ota poklad", „Toto není palindrom".

### Princip
Palindrom je text, který se čte stejně zepředu i zezadu. Před porovnáním se text
**normalizuje**, aby nevadily mezery, interpunkce, velikost písmen ani diakritika:

1. **Odstranění diakritiky** – přes Unicode normalizaci `FormD`, která rozloží písmeno
   na základní znak + diakritické znaménko (*NonSpacingMark*); znaménka se zahodí
   (`á → a`, `ř → r`, `ě → e`). To je klíčové např. u „Kobyla **má** mal**ý** bok",
   kde se jinak liší `y` a `ý`.
2. **Malá písmena** a ponechání jen písmen a číslic (`-replace '[^\p{L}\p{Nd}]', ''`).
3. Porovnání normalizovaného řetězce s jeho **obrácenou** variantou
   (`[array]::Reverse`).

### Klíčová část kódu
```powershell
function Get-NormalizovanyText {
    param([string]$Vstup)
    $bezDiakritiky = Remove-Diakritika $Vstup           # FormD + zahození NonSpacingMark
    return ($bezDiakritiky.ToLower() -replace '[^\p{L}\p{Nd}]', '')
}

function Test-Palindrom {
    param([string]$Vstup)
    $cisty = Get-NormalizovanyText $Vstup
    $znaky = $cisty.ToCharArray()
    [array]::Reverse($znaky)
    return ($cisty -eq (-join $znaky))
}
```

### Ověřený výstup
```
=== Testovací příklady ===
  [ANO] 'Jelenovi pivo nelej' je palindrom.
        normalizovaně: jelenovipivonelej
  [ANO] 'Kobyla má malý bok' je palindrom.
        normalizovaně: kobylamamalybok
  [ANO] 'Kupředu udeř puk' je palindrom.
        normalizovaně: kupreduuderpuk
  [ANO] 'Dal kopat Ota poklad' je palindrom.
        normalizovaně: dalkopatotapoklad
  [NE]  'Toto není palindrom' NENÍ palindrom.
        normalizovaně: totonenipalindrom
```

---

## 3.2 – `text-statistiky.ps1`

### Zadání
Programu v terminálu předám text a on vypíše: počet znaků **s mezerami** i **bez mezer**,
počet **samohlásek** a počet **slov**.

### Kód
```text-statistiky
# Úloha 3.2: Statistiky zadaného textu.
# Vypíše:
#   - počet znaků s mezerami
#   - počet znaků bez mezer
#   - počet samohlásek (včetně českých s diakritikou)
#   - počet slov
#
# Text lze předat jako argument(y) na příkazovém řádku, nebo zadat interaktivně.

param(
    [Parameter(Position = 0, ValueFromRemainingArguments = $true)]
    [string[]]$Text
)

# Samohlásky včetně českých znaků s diakritikou (malá i velká).
$samohlasky = 'aáeéěiíoóuúůyýAÁEÉĚIÍOÓUÚŮYÝ'

function Get-Statistiky {
    param([string]$Vstup)

    $znakySMezerami = $Vstup.Length
    $znakyBezMezer  = ($Vstup -replace '\s', '').Length

    $pocetSamohlasek = 0
    foreach ($znak in $Vstup.ToCharArray()) {
        if ($samohlasky.Contains($znak)) { $pocetSamohlasek++ }
    }

    # Slova = skupiny neprázdných znaků oddělené bílými znaky.
    $slova     = $Vstup -split '\s+' | Where-Object { $_ -ne '' }
    $pocetSlov = @($slova).Count

    return [PSCustomObject]@{
        Text           = $Vstup
        ZnakySMezerami = $znakySMezerami
        ZnakyBezMezer  = $znakyBezMezer
        Samohlasky     = $pocetSamohlasek
        Slova          = $pocetSlov
    }
}

function Show-Statistiky {
    param([string]$Vstup)

    $s = Get-Statistiky $Vstup

    Write-Host '=========================================' -ForegroundColor Cyan
    Write-Host ('Text: {0}' -f $s.Text)
    Write-Host '-----------------------------------------'
    Write-Host ('  Znaků s mezerami : {0}' -f $s.ZnakySMezerami)
    Write-Host ('  Znaků bez mezer  : {0}' -f $s.ZnakyBezMezer)
    Write-Host ('  Samohlásek       : {0}' -f $s.Samohlasky)
    Write-Host ('  Slov             : {0}' -f $s.Slova)
    Write-Host '=========================================' -ForegroundColor Cyan
    Write-Host ''
}

# --- Text předán jako argument(y) na příkazovém řádku ---
if ($Text -and $Text.Count -gt 0) {
    Show-Statistiky ($Text -join ' ')
    return
}

# --- Interaktivní zadání ---
$zadany = Read-Host 'Zadejte text (Enter ukončí)'
while (-not [string]::IsNullOrWhiteSpace($zadany)) {
    Show-Statistiky $zadany
    $zadany = Read-Host 'Zadejte další text (Enter ukončí)'
}
Write-Host 'Hotovo.' -ForegroundColor Cyan


```

---


Testovací text:
> „Lewis Powell působil jako právník specializující se na tabákový průmysl ve
> společnosti Philip Morris. Byl pověřen, aby pro Americkou obchodní komoru vypracoval
> důvěrný dokument s cílem obnovit a rozšířit vliv korporací."
>
> Očekávané hodnoty: **31 slov, 77 samohlásek, 219 znaků.**

### Princip
| Veličina | Jak se počítá |
|----------|---------------|
| Znaky s mezerami | `$Vstup.Length` |
| Znaky bez mezer | délka po odstranění bílých znaků: `($Vstup -replace '\s','').Length` |
| Samohlásky | počítají se znaky obsažené v množině `aáeéěiíoóuúůyýAÁEÉĚIÍOÓUÚŮYÝ` (české samohlásky včetně diakritiky a včetně `y/ý`) |
| Slova | `$Vstup -split '\s+'`, prázdné položky se zahodí, a spočítá se jejich počet |

### Klíčová část kódu
```powershell
$samohlasky = 'aáeéěiíoóuúůyýAÁEÉĚIÍOÓUÚŮYÝ'

$znakySMezerami = $Vstup.Length
$znakyBezMezer  = ($Vstup -replace '\s', '').Length

$pocetSamohlasek = 0
foreach ($znak in $Vstup.ToCharArray()) {
    if ($samohlasky.Contains($znak)) { $pocetSamohlasek++ }
}

$slova     = $Vstup -split '\s+' | Where-Object { $_ -ne '' }
$pocetSlov = @($slova).Count
```

### Ověřený výstup (testovací text)
```
=========================================
Text: Lewis Powell působil jako právník specializující se na tabákový průmysl ve
společnosti Philip Morris. Byl pověřen, aby pro Americkou obchodní komoru vypracoval
důvěrný dokument s cílem obnovit a rozšířit vliv korporací.
-----------------------------------------
  Znaků s mezerami : 219
  Znaků bez mezer  : 189
  Samohlásek       : 77
  Slov             : 31
=========================================
```

Hodnoty **219 znaků / 77 samohlásek / 31 slov** přesně odpovídají zadání
(počet znaků 219 je *s mezerami*; bez mezer je jich 189).
