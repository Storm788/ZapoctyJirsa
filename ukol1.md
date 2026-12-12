# Úloha 1 – OWASP Juice Shop: „Christmas Special"

**Zadání:** V aplikaci OWASP Juice Shop si kupte Vánoční speciál z roku 2014 a při
nákupu uplatněte kupón na 50 % slevu z října 2026. Postup podrobně popište a doložte
snímky obrazovek.

**Prostředí:**

| Komponenta | Hodnota |
|---|---|
| OWASP Juice Shop | `http://localhost:3000` (Docker, verze 20.2.0) |
| Útočné prostředí | Kali Linux (virtuální stroj) |
| Proxy / nástroj | Burp Suite Community 2026.2.3 (Repeater) |
| Přihlášený účet | `admin@juice-sh.op` (`bid = 1`) |

---

## Shrnutí řešení

Úloha má dvě navzájem provázané části:

1. **Vánoční speciál z roku 2014** – produkt *Christmas Super-Surprise-Box (2014
   Edition)* (`id = 10`) je v databázi **logicky smazaný** (má vyplněný sloupec
   `deletedAt`), takže se v obchodě nenabízí. Nejdřív ho odhalíme **SQL injekcí** ve
   vyhledávání a poté ho **přes REST API vložíme do košíku** (přes UI to nejde, produkt
   není klikatelný).
2. **Kupón na 50 % slevu** – kupóny Juice Shopu nejsou náhodné, ale vznikají
   **zakódováním Z85** řetězce `MMMYY-<sleva>`. Pro říjen 2026 a 50 % zakódujeme
   `OCT26-50` → `pEw8phz3^u`. Kupón je ale platný **jen ve svém měsíci**; protože
   laboratorní server běží v prosinci 2026, server říjnový kupón odmítne a stejnou
   technikou použijeme kupón aktuálního měsíce `DEC26-50` → `l}6D#hz3^u`.

Veškerá komunikace probíhá přes **Burp Suite Repeater**.

---

## Část A – Odhalení a objednání vánočního speciálu

### Krok 1 – Odhalení smazaného produktu SQL injekcí

Vyhledávací pole posílá dotaz na `GET /rest/products/search?q=<text>`. Parametr `q` se
vkládá přímo do SQL dotazu `SELECT * FROM Products WHERE ... deletedAt IS NULL`, takže
je zranitelný vůči SQL injekci. Pomocí `UNION SELECT` obejdeme filtr `deletedAt IS NULL`
a zobrazíme **všechny** produkty včetně smazaných.

Počet sloupců tabulky `Products` (ve verzi 20.2.0 je to **9**) jsme ověřili pomocí
`ORDER BY`. Do parametru `q` pak injektujeme:

```
qwert')) UNION SELECT id,name,description,price,deluxePrice,image,createdAt,updatedAt,deletedAt FROM Products--
```

Celý požadavek v Repeateru (URL-zakódovaný `q`):

```
GET /rest/products/search?q=qwert%27))+UNION+SELECT+id,name,description,price,deluxePrice,image,createdAt,updatedAt,deletedAt+FROM+Products-- HTTP/1.1
Host: localhost:3000
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
```

V odpovědi `200 OK` se objeví i hledaný produkt – **`id:10` „Christmas
Super-Surprise-Box (2014 Edition)"** s vyplněným `deletedAt`.


![SQLi – odhalení smazaného produktu id 10]<img width="2542" height="1447" alt="Snímek obrazovky 2026-12-12 130340" src="https://github.com/user-attachments/assets/291acf0b-cbf8-45ae-824f-97113b57be8f" />
*Snímek 01 – SQL injekce v Repeateru; v odpovědi produkt `id:10` „Christmas
Super-Surprise-Box (2014 Edition)" s `deletedAt`.*

### Krok 2 – Získání požadavku na vložení do košíku

V obchodě přidáme do košíku libovolný produkt (např. Apple Juice). Vzniklý požadavek
**`POST /api/BasketItems`** z Burp *Proxy → HTTP history* pošleme do **Repeateru**
(*Send to Repeater*).

![Odeslání požadavku do Repeateru]<img width="1597" height="896" alt="Snímek obrazovky 2026-12-12 130456" src="https://github.com/user-attachments/assets/bbf6d8a8-7be3-404a-9342-fe88d0c61d2a" />

*Snímek 02 – v Burpu posíláme zachycený požadavek do Repeateru.*

### Krok 3 – Vložení produktu 10 do košíku přes REST API

V Repeateru upravíme tělo požadavku: `ProductId` na `10`, `BasketId` na `1` (náš košík):

```
POST /api/BasketItems/ HTTP/1.1
Host: localhost:3000
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1Qi...

{"ProductId":10,"BasketId":1,"quantity":1}
```

Server odpoví `200 OK` a `status: success` – smazaný produkt je v košíku, přestože ho
v obchodě nelze přidat kliknutím (**Broken Access Control / chybějící validace**).

![POST /api/BasketItems – úspěch]<img width="1597" height="907" alt="Snímek obrazovky 2026-12-12 131221" src="https://github.com/user-attachments/assets/4dfd426b-0a1f-411c-812e-590c89f0d019" />

*Snímek 03 – `POST /api/BasketItems` s `ProductId:10` a odpověď
`{"status":"success","data":{"ProductId":10,"BasketId":1,...}}`.*

### Krok 4 – Kontrola košíku

V **Your Basket** je nyní *Christmas Super-Surprise-Box (2014 Edition)* za 29,99.

![Košík s vánočním speciálem]<img width="2555" height="1462" alt="Snímek obrazovky 2026-12-12 131243" src="https://github.com/user-attachments/assets/f5195440-9622-4ead-9e38-668f4c9b86ac" />

*Snímek 04 – košík účtu `admin@juice-sh.op` obsahuje „Christmas Super-Surprise-Box
(2014 Edition)" (29.99).*

---

## Část B – Padělání a uplatnění kupónu na 50 %

### Krok 5 – Odvození kupónu

Juice Shop generuje měsíční kupóny deterministicky: vezme řetězec `MMMYY-<sleva>`
(třípísmenná zkratka měsíce VELKÝMI písmeny + dvojčíslí roku + pomlčka + sleva v %)
a zakóduje ho algoritmem **Z85** (Base85 dle ZeroMQ). Kupón je platný **pouze
v odpovídajícím měsíci a roce**.

| Vstup | Z85 kupón | URL-kódování |
|---|---|---|
| `OCT26-50` (zadání – říjen 2026) | `pEw8phz3^u` | `pEw8phz3%5Eu` |
| `DEC26-50` (aktuální měsíc serveru) | `l}6D#hz3^u` | `l%7D6D%23hz3%5Eu` |

### Krok 6 – Pokus o říjnový kupón (ze zadání)

Nejprve zkusíme kupón přesně dle zadání `OCT26-50` → `pEw8phz3^u`:

```
PUT /rest/basket/1/coupon/pEw8phz3%5Eu HTTP/1.1
Host: localhost:3000
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
```

Server odpoví **`404 Not Found – "Invalid coupon."`**. Kupón je totiž vázaný na
**aktuální měsíc** a laboratorní server běží v **prosinci 2026**, takže říjnový kupón
je mimo své platné období.

![Říjnový kupón odmítnut]<img width="1592" height="895" alt="Snímek obrazovky 2026-12-12 131811" src="https://github.com/user-attachments/assets/c982d012-4307-4299-b7b7-3575aef4749c" />

*Snímek 05 – `PUT .../coupon/pEw8phz3%5Eu` (OCT26-50) vrací `404 Invalid coupon.` –
kupón je mimo svůj měsíc.*

### Krok 7 – Uplatnění kupónu aktuálního měsíce

Stejnou technikou (Z85 z `MMMYY-50`) vygenerujeme kupón pro aktuální měsíc
`DEC26-50` → `l}6D#hz3^u` a uplatníme ho (znaky `}`, `#`, `^` jsou v URL zakódované):

```
PUT /rest/basket/1/coupon/l%7D6D%23hz3%5Eu HTTP/1.1
Host: localhost:3000
Authorization: Bearer eyJ0eXAiOiJKV1Qi...
```

Server odpoví **`{"discount":50}`** – padělaný kupón byl přijat a na košík je navázána
50% sleva.

![50% kupón přijat]<img width="1597" height="897" alt="Snímek obrazovky 2026-12-12 131623" src="https://github.com/user-attachments/assets/a7940ad3-e37a-4d0e-a1e7-6d23b464e730" />

*Snímek 06 – `PUT .../coupon/l%7D6D%23hz3%5Eu` (DEC26-50) vrací `{"discount":50}`.*

Před samotným checkoutem ještě ověříme, že je sleva na košíku stále navázaná (opětovné
odeslání vrací stejných `{"discount":50}`).

![Kupón potvrzen před objednávkou]<img width="1592" height="896" alt="Snímek obrazovky 2026-12-12 132254" src="https://github.com/user-attachments/assets/7ff593ed-b3c4-4e04-8738-02f9c6fa6563" />

*Snímek 07 – kontrola před objednávkou: kupón stále platí, `{"discount":50}`.*

---

## Část C – Dokončení objednávky a ověření

### Krok 8 – Objednávka (checkout)

V UI projdeme **Checkout** (doručovací adresa, způsob doručení, platební karta) a
objednávku potvrdíme. V **Order Summary** je vidět uplatněná sleva:

- **Items:** 29.99
- **Delivery:** 0.99
- **Promotion:** 14.99 (50 % z ceny produktu)
- **Total Price:** **15.99**

![Dokončená objednávka s 50% slevou]<img width="2556" height="1525" alt="Snímek obrazovky 2026-12-12 132343" src="https://github.com/user-attachments/assets/d5b38887-1a7d-47f3-8447-7e49ee3a2f30" />

*Snímek 08 – „Thank you for your purchase!"; Order Summary se slevou Promotion 14.99
a Total Price 15.99. Objednán „Christmas Super-Surprise-Box (2014 Edition)".*

### Krok 9 – Ověření na Score Boardu

Objednáním vánočního speciálu z roku 2014 je challenge **„Christmas Special"** splněna.
Juice Shop to potvrdí zeleným bannerem a na stránce **Score Board**
(`/#/score-board`) se challenge označí jako vyřešená.

![Challenge splněna – Score Board]<img width="2552" height="1472" alt="image" src="https://github.com/user-attachments/assets/d92e0546-d914-4a61-b23b-a4a074a08584" />

*Snímek 09 – „You successfully solved a challenge: Christmas Special (Order the
Christmas special offer of 2014.)" na stránce Score Board.*

---

## Zneužité zranitelnosti (shrnutí)

| # | Zranitelnost | Kde | Dopad |
|---|---|---|---|
| 1 | SQL Injection (UNION-based) | `GET /rest/products/search?q=` | obejití filtru `deletedAt`, čtení skrytých dat |
| 2 | Broken Access Control / chybějící validace | `POST /api/BasketItems` | vložení smazaného produktu do košíku |
| 3 | Předvídatelné (padělatelné) kupóny | Z85(`MMMYY-sleva`) | vytvoření platného kupónu bez autorizace |

> **Poznámka ke kupónu ze zadání:** Kupón `OCT26-50` → `pEw8phz3^u` byl padělán přesně
> podle zadání (říjen 2026, 50 %). Protože je ale platnost kupónu v Juice Shopu vázaná na
> aktuální měsíc serveru (zde prosinec 2026), server říjnový kupón odmítl (snímek 05).
> Pro doložení 50% slevy byl proto stejnou technikou vytvořen kupón aktuálního měsíce
> `DEC26-50`. Pokud by měl projít přímo říjnový kupón, stačí ve VM nastavit systémové
> datum na říjen 2026 a Juice Shop restartovat.
