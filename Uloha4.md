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

Dva samostatné skripty. Oba umí pracovat s textem předaným na příkazovém řádku
i zadaným interaktivně v terminálu.

| Skript | Úkol |
|--------|------|
| [`palindrom.ps1`](palindrom.ps1) | Ověří, zda je zadaný text palindrom |
| [`text-statistiky.ps1`](text-statistiky.ps1) | Počet znaků (s mezerami i bez), samohlásek a slov |

```powershell
pwsh -File ./palindrom.ps1                        # testovací příklady + interaktivní režim
pwsh -File ./palindrom.ps1 "Kobyla má malý bok"   # jen jeden text

pwsh -File ./text-statistiky.ps1 "Nějaký text"    # text z příkazového řádku
pwsh -File ./text-statistiky.ps1                  # interaktivní režim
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
