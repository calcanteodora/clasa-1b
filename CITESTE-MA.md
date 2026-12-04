# Clasa I B – aplicația pe GitHub, cu Firebase

Aplicația stă pe GitHub Pages, iar datele stau în Firebase (gratuit). Ce modifici tu apare singur, în câteva secunde, pe telefoanele tuturor. Se poate instala pe telefon și pe laptop.

Durează cam 20 de minute, o singură dată.

## Ce e în folder

| Fișier | Ce face |
|---|---|
| `index.html` | aplicația |
| `firebase-config.js` | aici lipești datele proiectului tău Firebase |
| `firestore.rules` | cine are voie să citească și să modifice |
| `manifest.json`, `sw.js`, `icon-*.png` | fac aplicația instalabilă și o pornesc și fără internet |

## 1. Creează proiectul Firebase

1. Intră pe https://console.firebase.google.com cu contul tău Google.
2. **Create a project** (sau „Add project”). Dă-i un nume, de exemplu `clasa-1b`. Google Analytics nu-ți trebuie, îl poți opri.
3. Rămâi pe planul gratuit **Spark**. Pentru o clasă ajunge cu mult.

## 2. Pornește baza de date

1. În meniul din stânga: **Build → Firestore Database → Create database**.
2. Alege o locație din Europa (de exemplu `eur3` sau `europe-west`).
3. Alege **Start in production mode**.
4. Intră în tabul **Rules**, șterge tot ce e acolo, lipește conținutul fișierului `firestore.rules` și apasă **Publish**.

## 3. Pornește logarea cu Google

1. **Build → Authentication → Get started**.
2. Tabul **Sign-in method → Google → Enable**, alege adresa ta de suport, **Save**.
3. Tot acolo: **Add new provider → Email/Password → Enable** (doar primul comutator, nu „Email link”), **Save**. Așa pot intra și părinții fără Gmail.
4. Tabul **Templates**: jos, la „Template language”, alege **Romanian**. Emailurile de confirmare și de parolă nouă pleacă în română.
5. Tabul **Settings → Authorized domains → Add domain** și scrie `NUMELE-TAU.github.io` (numele tău de pe GitHub, fără `https://` și fără nimic după).

## 4. Leagă aplicația de proiect

1. Rotița de lângă „Project Overview” → **Project settings**.
2. Jos, la **Your apps**, apasă iconița **</>** (Web). Dă-i un nume, nu bifa Hosting, **Register app**.
3. Îți arată un bloc `const firebaseConfig = { apiKey: "...", ... }`.
4. Deschide `firebase-config.js` și completează fiecare rând cu valorile de acolo. Rezultatul arată așa:

```js
window.FIREBASE_CONFIG = {
  apiKey: "AIza...",
  authDomain: "clasa-1b.firebaseapp.com",
  projectId: "clasa-1b",
  storageBucket: "clasa-1b.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc123"
};
```

Datele astea nu sunt secrete. Pot sta liniștite pe GitHub: cine intră și ce vede hotărăsc regulile de la pasul 2.

## 5. Pune fișierele pe GitHub

1. În repository-ul tău: **Add file → Upload files**. Trage toate fișierele din folder (inclusiv `firebase-config.js` completat) și apasă **Commit changes**. Dacă aveai deja un `index.html`, îl înlocuiește.
2. **Settings → Pages**: la „Source” alege **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
3. După 1–2 minute, adresa e `https://NUMELE-TAU.github.io/NUMELE-REPO/`.

Nu pune în repository nicio copie cu datele clasei (fișiere de backup, exporturi WhatsApp). Repository-ul public îl poate citi oricine.

## 6. Intră prima

Deschide adresa și apasă **Intră cu Google**. **Primul cont care intră devine administrator**, așa că intră tu înaintea tuturor.

## 7. Mută datele din aplicația din Claude

1. În aplicația din Claude: **Mai mult → Setări și copie → Copiază copia**.
2. În aplicația nouă: **Mai mult → Setări și copie**, lipește în căsuța de copie și apasă **Încarcă copia**.

## 8. Dă acces părinților

Trimite pe grup link-ul aplicației. Fiecare părinte:
1. intră cu Google sau își face cont cu email și parolă (primește un email de confirmare, deschide link-ul și apasă „Am confirmat”);
2. scrie numele lui și al copilului și apasă **Trimite cererea**.

Tu vezi pe Acasă „O cerere nouă de acces”. Apeși **Vezi**, apoi **Aprobă** sau **Respinge**. După ce aprobi, aplicația i se deschide singură părintelui.

Poți adăuga și direct adrese, din **Setări și copie → Cine are acces → Modifică lista**:
- **Pot modifica**: tu și, dacă vrei, încă o mamă care te ajută. Pot schimba orice și văd cadourile pentru doamne.
- **Doar citesc**: părinții.

Părinții nu văd: butoanele de modificare, cadourile, listele de bifat și cine a dat bani anonim. Văd orarul, temele, evenimentele, colectările (cine a plătit), sondajele, lunile dulci, pierdutele și avizierul.

## 9. Instalarea pe telefon și laptop

- **Android (Chrome)**: meniul ⋮ → **Adaugă pe ecranul de pornire** / **Instalează aplicația**.
- **iPhone (Safari)**: butonul de partajare → **Adaugă pe ecranul principal**.
- **Laptop (Chrome sau Edge)**: iconița de instalare din dreapta barei de adresă.

Pe grupul de WhatsApp poți trimite doar link-ul și pașii de mai sus.

## Ce e nou (decembrie 2026)

Dacă ai pus deja aplicația pe GitHub, fă trei lucruri:
1. Înlocuiește în repo `index.html` și `sw.js`.
2. În Firebase, la **Firestore Database → Rules**, lipește din nou tot conținutul din `firestore.rules` și apasă **Publish**. Fără regulile noi nu merg voturile, mesajele către școală și legăturile cont–copil.
3. După ce intri, mergi la **Setări → Cine are acces** și leagă fiecare cont de copilul lui, inclusiv contul tău.

**Documente și poze.** Aplicația nu păstrează fișiere, ci link-uri din Google Drive. Pui fișierul în Drive, apeși **Distribuie → Oricine are linkul**, copiezi linkul și îl lipești în aplicație, câte unul pe rând, așa: `Bon Kaufland | https://drive.google.com/…`.

**Doar pentru mine** (în „Mai mult”): Notițele mele, Liste de bifat, Cadouri pentru doamne, Șabloane, Mesaje de la părinți. Părinții nu le văd în aplicație.

## Bine de știut

- **Fără internet**: aplicația pornește și arată ultimele date văzute. Ce modifici se trimite când revine internetul.
- **Actualizări**: când urci un `index.html` nou pe GitHub, telefoanele îl iau la următoarea deschidere cu internet.
- **„Din grupul doamnei”** (citirea automată a mesajelor cu AI) nu există în versiunea asta. Pentru ea ar trebui o cheie plătită de API și un mic server. Mesajele le treci de mână, ca până acum, sau le lipești în aplicația din Claude și muți apoi copia.
- **Limita gratuită** Firebase: 50.000 de citiri și 20.000 de scrieri pe zi. O clasă de 28 de copii folosește o mică parte.
- **Părintele n-a primit emailul de confirmare**: să se uite în Spam sau să apese „Retrimite emailul”. Cu parola uitată apasă „Am uitat parola”.
- **Dacă ai greșit ordinea** și a intrat altcineva primul: în Firebase, **Firestore Database → Data → acces → lista**, pune adresa ta la `admini`.

## Doamna învățătoare în aplicație

1. Doamna își face cont (Google sau e-mail) și bifează „Nu am copil în clasă: sunt doamna învățătoare sau profesor”.
2. Tu o aprobi în Setări → Cereri. Se leagă singură ca „Doamna / profesor”.
3. Doamna vede doar citire: orarul, temele cu termen, evenimentele, proiectele, avizierul, documentele.
4. Nu vede: Bani, Sondaje, Mesaj către școală și nimic din „Doar pentru mine”. Evenimentele sau anunțurile care conțin „cadou”, „felicitare” sau „surpriză”, ori la care ai bifat „Ascunde de doamna învățătoare”, nu îi apar.
5. Nu o trece niciodată la „poate modifica”: un administrator vede tot, inclusiv cadourile.

## Doi părinți pentru același copil

Fiecare părinte își face contul lui și cere acces. În Setări → Cine are acces legi ambele adrese de același copil. Un vot contează o dată pe copil: dacă votează amândoi, rămâne ultimul vot.

## Fișele de la „Călătoria în jurul lumii”

Fișele țărilor (Fisa_*.jpg), biletele de îmbarcare (Bilete_*.jpg), coperta albumului și raportul școlii stau lângă aplicație. Le urci pe GitHub împreună cu restul fișierelor, toate în același loc, fără foldere. În aplicație se deschid direct, într-o fereastră cu „Închide” și „Descarcă”.

Atenție: pe GitHub Pages aceste fișiere le poate deschide oricine are adresa exactă. Nu pune acolo nimic personal. „Propunerile” tale nu sunt printre ele: pentru ele folosește un link din Google Drive.
