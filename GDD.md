# HoloGame P – Game Design Document (GDD)

## 1. Naslovna stranica

**Naziv igre:** HoloGame P  
**Datum:** 3. travnja 2025.  
**Inačica:** 1.1  
**Članovi tima:**
- Lana Maček  
- Domagoj Lovošević  
- Tin Muhar  
- Marin Vabec
- Josip Novak
- Robert Domgjonaj  

---

## 2. Sadržaj

*(Automatski generiran putem alata ili ručno popunjen kasnije)*

---

## 3. Sažetak

### Koncept igre
*HoloGame P* je 3D steampunk platformer dizajniran za inovativnu piramidalnu zaslonsku platformu koja koristi Pepper's Ghost efekt za prikaz sadržaja u obliku "holograma". Igra se igra u **singleplayer** modu, a korisnik upravlja likom pomoću mobilnog uređaja spojenog na konzolu putem bežične pristupne točke.

### Jedinstvenost
- Prikaz igre u "hologramskoj" piramidi  
- Interakcija putem mobilnog uređaja (web-based gamepad)  
- Steampunk vizualni identitet  
- Sučelje i gameplay dizajnirani za specifičnu fizičku platformu  

### Ciljna publika
- Casual igrači  
- Posjetitelji izložbi i interaktivnih instalacija  
- Ljubitelji steampunka i retro tehnologije  
- Studenti i edukativne demonstracije  

---

## 4. Igranje

### Osnovne mehanike igre
- Kretanje, skakanje, izbjegavanje prepreka  
- Skupljanje gear-ova (mehaničkih dijelova)  
- Aktivacija strojeva za napredak kroz razine  

### Progresija igre
- **Level 1 – Radionica**: početna razina s malim brojem platformi  
- **Level 2 – Parna tvornica**: srednja težina, više prepreka i pokretnih platformi  
- **Level 3 – Leteći brod**: najzahtjevnija razina s najvećim brojem platformi i vertikalnom navigacijom  

### Izazovi i nagrade
- Izbjegavanje parne pare, rotirajućih strojeva i pokretnih prepreka  
- Prikupljanje gear-ova otključava prolaze i bonus točke  
- Igrač se nagrađuje bodovima za brzinu i preciznost  

### UI/UX
- Mobilni uređaj prikazuje virtualni gamepad s tipkama za kretanje i skakanje  
- Na zaslonu: HUD s brojem skupljenih gear-ova, vremenom i zdravljem  
- Glavno sučelje i splash screen oblikovani u steampunk stilu  

---

## 5. Priča i okružje

### Narativ
U svijetu vođenom parnim strojevima, glavni lik mora proći kroz zaboravljene industrijske objekte i ponovno pokrenuti centralni reaktor koji održava ravnotežu u gradu.

### Postavke svijeta
- Industrijsko steampunk okruženje s bakrom, zupčanicima i parom  
- Svaki level smješten u drugačiji aspekt steampunk infrastrukture (radionica, tvornica, zračni brod)  

### Lik
- Jedan igrivi lik: neutralni protagonist bez posebnih moći ili power-upova  

---

## 6. Vizuali

### Vizualni stil
- Steampunk elementi: zupčanici, cijevi, dim, starinske teksture  
- Visoki kontrast i jasan prikaz zbog ograničenja hologramskog prikaza  

### Dizajn lika
- Lik obučen u mehaničarsku odjeću s karakterističnim steampunk dodacima (npr. zaštitne naočale, remenje)

### Dizajn okružja
- **Level 1**: jednostavna radionica s nekoliko platformi  
- **Level 2**: kompleksna tvornica s mehaničkim opasnostima  
- **Level 3**: leteći brod s nestabilnim i visećim platformama  

---

## 7. Zvuk i glazba

### Zvučni efekti
- Parni zvukovi, mehanički klikovi, otvaranje vrata, aktivacija strojeva  
- Zvukovi skoka, slijetanja i sudara s preprekama  

### Glazba
- Steampunk soundtrack s retro industrijskim instrumentima  
- Svaki level ima jedinstvenu glazbenu temu  

---

## 8. Tehnički opis

### Game Engine
- Blender Game Engine (UPBGE)  
- Programski jezik: Python  

### Platforme
- Linux-based konzola s piramidalnim prikazom  
- Mobilni uređaji kao kontroleri putem lokalne web aplikacije  

### Sustavski zahtjevi
- OS: Ubuntu  
- CPU: Intel i7  
- GPU: GTX 1660 SUPER  
- RAM: 16 GB  
- Softver: UPBGE, Python (`pyautogui`, `flask`, `socket`)  

---

## 9. Plan razvoja

### Ključne točke
- **Tjedan 2**: Odabir voditelja  
- **Tjedan 3**: Projektni plan i GDD  
- **Tjedni 4–10**: Izrada levela, mehanika i testiranje sučelja  
- **Tjedni 11–12**: Integracija s konzolom i testiranje  
- **Tjedni 13–14**: Završno poliranje vizuala i zvuka  
- **Tjedni 15–16**: Dokumentacija, prezentacija, objava  

### Pregled proračuna
- Softver: open source (Blender, UPBGE)  
- Asseti: besplatni / AI generirani uz poštivanje licenci  
- Hardver: korištenje postojeće opreme  

### Analiza rizika
- Prikaz na piramidalnom zaslonu može zahtijevati prilagodbe  
- Potencijalni problemi s mobilnim povezivanjem  
- Vremenska ograničenja – fallback na gotove assete ako zatreba  

---

## 10. Marketing i monetizacija

### Marketinška strategija
- Objava na itch.io  
- Video demonstracija rada u piramidi  
- Prezentacija na fakultetu  

### Monetizacija
- Igra nije komercijalna  
- Potencijal za edukativne i promotivne demonstracije  

---

## 11. Dodaci

### Reference
- Inspiracija: *Machinarium*, *SteamWorld Dig*, *LittleBigPlanet*  
- Moodboard: Pinterest kolekcija steampunk referenci  

### Izvori i licence
- Asseti: OpenGameArt, Kenney.nl, AI generirani (CC0, GPL)  
- Glazba: Free Music Archive, licencirano za nekomercijalnu upotrebu  

### Rječnik
- **Gear**: Kolekcionabilni objekt koji igrač prikuplja  
- **UPBGE**: Blender Game Engine fork s podrškom za modernije značajke  
- **Pepper's Ghost**: Iluzija projekcije korištena za prikaz "holograma"  

### Dnevnik promjena
- **v1.0 – 03.04.2025.**: Prva verzija  