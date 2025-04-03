# HoloGame P – Game Design Document (GDD)

## 1. Naslovna stranica

**Naziv igre:** HoloGame P  
**Datum:** 3. travnja 2025.  
**Inačica:** 1.0  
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
*HoloGame P* je 3D steampunk platformer dizajniran za inovativnu piramidalnu zaslonsku platformu koja koristi Pepper's Ghost efekt za hologramski prikaz. Igra omogućuje više igrača da simultano upravljaju likovima pomoću mobilnih uređaja povezanih na konzolu putem bežične pristupne točke.

### Jedinstvenost
- Hologramski prikaz unutar piramidalnog zaslona  
- Mobilni uređaji kao gamepad kontroleri  
- Steampunk UI i grafika  
- Multiplayer podrška  

### Ciljna publika
- Casual igrači  
- Posjetitelji izložbi i edukativnih događanja  
- Ljubitelji steampunka  
- Studenti  

---

## 4. Igranje

### Osnovne mehanike igre
- Kretanje, skakanje, izbjegavanje prepreka  
- Skupljanje gear-ova  
- Aktivacija strojeva za otvaranje prolaza  
- Do 4 igrača simultano  

### Progresija igre
- **Level 1 – Radionica**: malo platformi, uvodna mehanika  
- **Level 2 – Parna tvornica**: srednja kompleksnost, rotirajuće platforme  
- **Level 3 – Leteći brod**: najviše platformi, vertikalna navigacija  

### Izazovi i nagrade
- Izbjegavanje pare i mehaničkih zamki  
- Gear-ovi otključavaju napredak  
- Tajne prostorije  
- Bodovanje po vremenu i sakupljenim gear-ovima  

### UI/UX
- Virtualni gamepad preko mobilne web aplikacije  
- HUD: vrijeme, gear count, health  
- Glavno sučelje i splash screen u steampunk stilu  

---

## 5. Priča i okružje

### Narativ
Igrači su mehaničari koji moraju ponovno pokrenuti središnji parni reaktor koji održava četiri steampunk grada.

### Postavke svijeta
Steampunk industrijska civilizacija s mehaničkim sustavima, dimom i bakrenim cijevima.

### Likovi
- **MechBoy**: balansiran lik  
- **Spark**: brz, ali slab  
- **Boiler**: spor, može gurati objekte  
- **GearGirl**: skače više, penje se lakše  

---

## 6. Vizuali

### Vizualni stil
- Steampunk: mesing, zupčanici, dim, kontrastni prikaz  
- Naglasak na jasnoću za hologramski prikaz  

### Dizajn likova
- Karikirani likovi s naočalama, cilindrima i alatima  

### Dizajn okružja
- **Level 1**: radionica s drvenim i metalnim platformama  
- **Level 2**: parna tvornica s cijevima i ventilima  
- **Level 3**: zračni brod s visećim platformama  

---

## 7. Zvuk i glazba

### Zvučni efekti
- Para, klikovi, aktivacija strojeva, skakanje, kolizije  

### Glazba
- Industrijski steampunk soundtrack s retro instrumentima  
- Svaki level ima vlastitu temu  

---

## 8. Tehnički opis

### Game Engine
- Blender Game Engine (UPBGE)  
- Python za gameplay i automatizaciju  

### Platforme
- Linux konzola (Ubuntu)  
- Piramidalni zaslon (Pepper’s Ghost)  
- Mobilni uređaji kao kontroleri  

### Sustavski zahtjevi
- OS: Ubuntu  
- CPU: Intel i7  
- GPU: GTX 1660 SUPER  
- RAM: 16 GB  
- Softver: UPBGE, Python (pyautogui, flask, socket)

---

## 9. Plan razvoja

### Ključne točke
- **Tjedan 2**: Odabir voditelja  
- **Tjedan 3**: Projektni plan i GDD  
- **Tjedni 4-10**: Izrada levela i mehanika  
- **Tjedni 11-12**: Testiranje s konzolom  
- **Tjedni 13-14**: Završni poliranje  
- **Tjedni 15-16**: Dokumentacija i objava  

### Pregled proračuna
- Softver: besplatan  
- Asseti: Open source / AI generirani  
- Hardver: postojeća oprema  

### Analiza rizika
- Problemi s prikazom u piramidi  
- Kašnjenje asseta → fallback rješenja  
- Mrežne smetnje → više testova  

---

## 10. Marketing i monetizacija

### Marketinška strategija
- itch.io objava  
- Demo na prezentaciji  
- Promotivni video s hologramskim prikazom  

### Monetizacija
- Igra nije komercijalna  
- Potencijal za showcase i edukaciju  

---

## 11. Dodaci

### Reference
- *Machinarium*, *SteamWorld Dig*, *LittleBigPlanet*  

### Izvori i licence
- Asseti: OpenGameArt, Kenney.nl, AI generirani (CC0, GPL itd.)  
- Glazba: Free Music Archive (besplatna licenca)

### Rječnik
- **Gear**: Kolekcionabil u igri  
- **UPBGE**: Blender Game Engine fork  
- **Splash screen**: Uvodna slika igre  

### Dnevnik promjena
- **v1.0 – 03.04.2025.**: Inicijalna verzija GDD-a
