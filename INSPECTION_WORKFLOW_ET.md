# Objekti kontrollringkäigu häälega fikseerimise lahendus (iPhone + AI + Excel)

## Eesmärk
Luua töövoog, kus saad objektil liikudes iPhone'iga kiiresti häälega fikseerida tähelepanekuid (rikkumised, tööohutus, keskkond, ehituslikud, kõrvalised) ning päeva lõpus saada automaatselt kategooriatesse jaotatud Exceli tabeli.

---

## Kuidas see töötab (lihtne vaade)
1. Vajutad iPhone'is ühte nuppu (Shortcuts / Action Button / Siri käsk).
2. Räägid olukorra mikrofoni (nt „Töötaja ilma kiivrita“, „Autol tagatuled mustad“, „Muldkeha erosioon“).
3. Salvestus saadetakse automaatselt API-sse.
4. AI teisendab hääle tekstiks ja lisab kirje päevikusse.
5. AI kategoriseerib kirje + pakub võimalikku lahendust.
6. Õhtul vajutad “Ekspordi” ja saad Exceli (või CSV), kus veerud:
   - kuupäev
   - sündmus
   - kategooria
   - võimalik lahendus

---

## Soovituslikud kategooriad
- **Tööohutus**
- **Keskkond**
- **Ehituslik**
- **Kõrvaline / Muu**

Soovi korral lisa alamkategooriad (nt „PPE puudus“, „Liikluskorraldus“, „Erosioon“, „Masina tehnoseisund“).

---

## iPhone kasutus (MVP)

### Variant A: Apple Shortcuts (kõige kiirem)
- Tee Shortcut nimega **“Lisa tähelepanek”**.
- Shortcut sammud:
  1. **Record Audio** (või Dictate Text).
  2. **Get Current Location** (valikuline, kuid kasulik).
  3. **Get Current Date**.
  4. **Send to endpoint** (HTTP POST oma API aadressile).
- Käivita:
  - Action Button'ist,
  - Home Screen ikoonist,
  - Siri käsuga: “Lisa tähelepanek”.

### Variant B: WhatsApp/Teams bot
- Räägid botile häälsõnumi.
- Bot transkribeerib ja lisab andmebaasi.
- Sobib kui meeskond tahab sama kanalit kasutada.

---

## Serveri/API arhitektuur

### Sisend
`POST /observations`

Näidispayload:
```json
{
  "timestamp": "2026-02-12T10:35:00+02:00",
  "source": "iphone-shortcut",
  "audio_url": "https://.../clip.m4a",
  "text": null,
  "location": {
    "lat": 58.37,
    "lon": 26.73,
    "label": "Objekt A, lõik 3"
  },
  "reporter": "Kasutaja Nimi"
}
```

### Töötlus
1. Kui tuli audio, transkribeeri (Whisper vms).
2. Lase LLM-il tagastada:
   - normaliseeritud sündmuse kirjeldus
   - kategooria
   - võimalik lahendus
   - prioriteet (Madal/Keskmine/Kõrge) *(soovituslik lisaväli)*
3. Salvesta andmebaasi.

### Väljund
`GET /export?date=2026-02-12&format=xlsx`

Tulemus: Excel fail.

---

## AI prompt kategooria määramiseks
Kasuta süsteemprompti stiilis:

> „Sa oled teedeehituse objekti inspektori assistent. Sinu ülesanne on klassifitseerida sündmus üheks kategooriaks: Tööohutus, Keskkond, Ehituslik, Kõrvaline. Tagasta lühike võimalik lahendus eesti keeles, praktiline ja tegevuspõhine.“

Sisend:
- transkribeeritud tekst
- asukoht
- aeg

Väljund (JSON):
```json
{
  "event": "Töötaja viibis tööalal ilma kaitsekiivrita",
  "category": "Tööohutus",
  "possible_solution": "Peata töö lõigus, juhenda töötajat, kontrolli PPE olemasolu ja fikseeri korduvkontroll 30 minuti jooksul."
}
```

---

## Näide sinu kirjeldatud stseenist

### Sisestatud häälekirjed
1. „Töötaja on ilma kiivrita kraavi serval.”
2. „Veoki tagatuled on pori all, nähtavus halb.”
3. „Muldkeha peal on erosioonijäljed pärast vihma.”

### Õhtune Excel (näidis)
| Kuupäev | Sündmus | Kategooria | Võimalik lahendus |
|---|---|---|---|
| 2026-02-12 10:12 | Töötaja tööalal ilma kaitsekiivrita | Tööohutus | Nõua kohene kiivri kasutus, tee ohutusbriefing, kontrolli kogu brigaadi PPE nõuete täitmine. |
| 2026-02-12 10:26 | Veoki tagatuled mustuse tõttu halvasti nähtavad | Tööohutus | Puhasta tuled enne liikumist, lisa juhi kontrollnimekirja valgustite kontroll iga vahetuse alguses. |
| 2026-02-12 10:44 | Muldkeha erosioon lõigul 3 | Ehituslik | Taasta profiil, paranda drenaaž, lisa ajutine erosioonitõke ja tee 24h järel järelkontroll. |

---

## Soovituslik tehniline stack
- **iPhone:** Apple Shortcuts
- **Automation:** n8n / Make / Power Automate
- **Backend:** Node.js (Express) või Python (FastAPI)
- **STT:** OpenAI Whisper API
- **LLM klassifitseerimine:** GPT mudel struktureeritud JSON väljundiga
- **Andmebaas:** PostgreSQL / Airtable / Google Sheets
- **Excel export:** `.xlsx` genereerimine (SheetJS/openpyxl)

---

## Praktiline MVP (1–2 päeva)
1. Shortcut salvestab heli + aeg + asukoht.
2. Webhook võtab vastu kirje.
3. Whisper teeb teksti.
4. GPT määrab kategooria + lahenduse.
5. Kirje salvestatakse Google Sheetsi.
6. Õhtul ekspordid Sheet’i Excelisse.

---

## Turvalisus ja kvaliteet
- Salvesta iga kirje juurde:
  - algne transkriptsioon,
  - AI töödeldud versioon,
  - kes tegi kirje,
  - millal tehtud.
- Lisa käsitsi parandamise võimalus enne lõplikku raportit.
- Hoia audit trail (kes muutis, mida muutis).

---

## Mida saad kohe teha
Kui soovid, järgmise sammuna saan koostada sulle:
1. täpse **iPhone Shortcuti samm-sammult seadistuse**, või
2. valmis **API skeemi + promptid**, või
3. **näidise CSV/Excel malli** ja valideerimisreeglid.

