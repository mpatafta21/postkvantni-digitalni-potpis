# 🔐 Projekt: Postkvantni digitalni potpis – SPHINCS+ i SLH-DSA

Ovaj projekt izrađen je u sklopu kolegija **Napredne mreže računala** na *Sveučilištu u Zagrebu, Fakultetu organizacije i informatike*.  
Tema projekta obuhvaća **postkvantne kriptografske algoritme** i implementaciju digitalnog potpisa otpornih na kvantne napade.

---

## 🎯 **Cilj projekta**
Cilj projekta je demonstrirati praktičnu implementaciju postkvantnih algoritama **SPHINCS+** i **SLH-DSA**, koji pružaju sigurnost čak i u kontekstu kvantnih računala.  
Projekt prikazuje postupak **generiranja ključeva, potpisivanja poruka i provjere potpisa** koristeći moderne hash-bazirane sheme potpisa.

---

## 🧠 **Opis rješenja**
Implementacija je izrađena u **programskom jeziku C** te koristi vlastiti API za SPHINCS+ i SLH-DSA algoritme.  
Aplikacija omogućuje korisniku da:
- generira par kriptografskih ključeva,
- potpiše proizvoljnu poruku,
- provjeri valjanost digitalnog potpisa,
- koristi grafičko sučelje izrađeno pomoću **GTK** biblioteke.

Projekt uključuje sve glavne komponente postkvantnog potpisa: **key generation, signing i verification**, uz pažljivo upravljanje memorijom i strukturama podataka.

---

## 🧩 **Korištene tehnologije**
- C programski jezik  
- GTK grafička biblioteka  
- Linux razvojno okruženje (GCC, Makefile)  
- SPHINCS+ i SLH-DSA algoritmi  
- Hash funkcije: SHA-256, SHAKE256

---

## ⚙️ **Upute za pokretanje**
1. Klonirajte repozitorij ili preuzmite ZIP datoteku.  
2. U terminalu pokrenite naredbu:
   ```bash
   make
   ./main
   ```
3. Pokrenut će se GTK aplikacija koja omogućuje generiranje ključeva, potpis i verifikaciju poruke.  
4. Svi generirani ključevi i potpisi spremaju se u lokalne datoteke u projektu.

---

## 📁 **Struktura repozitorija**
```
postkvantni-digitalni-potpis/
│
├── docs/
│   └── NMR_projekt_dokumentacija.pdf
│
├── src/
│   ├── main.c
│   ├── api.c
│   ├── api.h
│   ├── sphincs.c
│   ├── slhdsa.c
│   ├── Makefile
│   └── ...
│
├── screenshots/
│   └── example.png
│
└── README.md
```

---

## 🧾 **Teorijska podloga**
Postkvantni algoritmi potpisa poput **SPHINCS+** i **SLH-DSA** temelje se na **hash funkcijama** i ne ovise o problemima faktorizacije ili logaritama kao tradicionalne metode (RSA, ECDSA).  
Time su otporni na napade kvantnih računala koji bi ugrozili klasične algoritme.  
Projekt prikazuje kako se hash-bazirani potpisi mogu integrirati u stvarne aplikacije i sigurnosne protokole.

---

## 🏷️ **Oznake (tags)**
`#postkvantna-kriptografija` `#sphincs` `#slhdsa` `#digitalni-potpis`  
`#c-programiranje` `#gtk` `#sigurnost` `#napredne-mreže-računala` `#foi`

---

## 📚 **Dokumentacija**
Cjelovita teorijska i tehnička razrada projekta dostupna je u datoteci [`docs/NMR_projekt_dokumentacija.pdf`](docs/NMR_projekt_dokumentacija.pdf).
