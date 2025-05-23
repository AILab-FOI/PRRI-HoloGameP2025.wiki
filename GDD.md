# RoboRun – Game Design Document (GDD)

## 1. Naslovna stranica

**Naziv igre:** RoboRun 

**Datum:** 20. svibnja 2025.  
**Inačica:** 1.3.  
**Članovi tima:**
- Lana Maček  
- Domagoj Lovošević  
- Tin Muhar  
- Marin Vabec
- Josip Novak
- Robert Domgjonaj  

---

## 2. Sažetak

### Koncept igre
*RoboRun* je 3D steampunk platformer dizajniran za inovativnu piramidalnu zaslonsku platformu koja koristi Pepper's Ghost efekt za prikaz sadržaja u obliku holograma. Igra se igra u **singleplayer** modu, a korisnik upravlja likom pomoću mobilnog uređaja spojenog na konzolu putem bežične pristupne točke. Igrač igra kao mali robot Mossy koji sakuplja zupčanike kako bi popravio svoje zahrđale dijelove te izbjegava prepreke kako ga ne bi dodatno oštetile. Igra sadrži dva levela te igrač ima 3 života koje ako izgubi, mora igru započeti ispočetka.

### Jedinstvenost
- Prikaz igre u "hologramskoj" piramidi  
- Interakcija putem mobilnog uređaja (web-based gamepad)  
- Steampunk vizualni identitet  
- Sučelje i gameplay dizajnirani za specifičnu fizičku platformu  

### Ciljna publika
- Casual igrači  
- Posjetitelji FOI-ja 
- Ljubitelji steampunka i retro tehnologije  
- Studenti i edukativne demonstracije  

---

## 3. Igranje

### Osnovne mehanike igre
- Kretanje, skakanje, izbjegavanje prepreka  
- Skupljanje zupčanika (mehaničkih dijelova)  
- Sakupljanje ključa za napredak kroz razine 

### Progresija igre
- **Level 1** – Početna razina s malim brojem platformi, nekoliko osnovnih prepreka. SLuži za učenje mehanika i kretnji. 
- **Level 2** – Srednja razina, više prepreka, interakcija "leverom" za otvaranje nedostupnih područja, skrivene sobe.  

### Izazovi i nagrade
- Rješavanje "zagonetki" pomoću poluga
- Prikupljanje zupčanika čime se gledaju bodovi
- Izbjegavanje prepreka
- Moguće 3 pogreške za 3 života

### UI/UX
- Mobilni uređaj prikazuje virtualni gamepad s tipkama za kretanje, skakanje i interakciju
- Na zaslonu: HUD s brojem skupljenih zupčanika i brojem života
- Glavni UI igre u steampunk stilu

---


## 4. Vizuali

### Vizualni stil
- Steampunk elementi: zupčanici, cijevi, hrđa, robot
- Visoki kontrast i jasan prikaz zbog ograničenja hologramskog prikaza

### Dizajn lika
- Zahrđali robot koji se može kretati u svim smjerovima i skakati po platformama, sakupljati zupčanike te interactati s polugom i vratima.

### Dizajn okružja
- **Level 1**: prostor sa malim brojem platformi i prepreki, nema skrivenih soba ni težih zagonetki
- **Level 2**: dio sa težim preprekama i skrivenim sobama

---

## 5. Zvuk i glazba

### Zvučni efekti
- Zvukovi skoka, slijetanja, sakupljanja stvari i sudara s preprekama  

### Glazba
- Steampunk soundtrack s retro industrijskim instrumentima  
- Svaki level ima jedinstvenu glazbenu temu  

---

## 6. Tehnički opis

### Game Engine
- Blender Game Engine (UPBGE)  
- Programski jezik: Python  

### Platforme
- Linux-based konzola s piramidalnim prikazom  
- Mobilni uređaji kao kontroler

### Sustavski zahtjevi
- OS: Windows ili Linux
- CPU: 64-bitni četverojezgreni s minimalnom podrškom za SSE2
- GPU: 2GB VRAM minimum 
- RAM: 8GB minimum 
- Softver: UPBGE, Python

---

## 7. Plan razvoja

### Ključne točke
- **Tjedan 2**: Razvoj projektnog plana
- **Tjedan 3-12**: Izrada GD dokumenta 
- **Tjedni 4–5**: Izrada prototipa
- **Tjedni 6-11**: Glavna implementacija
- **Tjedni 11**: Testiranje, ispravak pogrešaka i finalna implementacija
- **Tjedni 12**: Završno testiranje, objava projekta i prezentacija projekta

### Pregled proračuna
- Softver: open source (Blender, UPBGE)  
- Asseti: besplatni / samostalno kreirani
- Hardver: korištenje postojeće opreme  

### Analiza rizika
- Kašnjenje u razvoju može utjecati na razinu dovršenosti projekta i količinu implementiranih ideja
- Nepoznavanje programa produljuje vrijeme izrade i povećava rizik kašnjena
- Loša suradnja i nedostatak komunikacije može smanjiti već male postojeće resurse i otežati izradu jedinstvenog i koherentnog rješenja

---

## 8. Marketing i monetizacija

### Marketinška strategija
- Objava na itch.io  
- Prikaz igre na ulazu fakulteta FOI 
- Prezentacija na fakultetu nakon dovršetka i objave igre

---

## 9. Dodaci

### Rječnik
- **UPBGE**: Blender Game Engine s podrškom za modernije značajke  
- **Pepper's Ghost HoloGame piramida**: Iluzija projekcije korištena za prikaz "holograma"  

---
