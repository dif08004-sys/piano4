# 🎄 Kalėdų pianinas

Krentančių natų programėlė vaikams (~8 m.), skirta mokytis groti pianinu kalėdines dainas.
Veikia naršyklėje, be jokio diegimo. Visa programėlė yra viename faile `index.html`.

## Ką moka
- **👂 Klausyk**: programėlė pagroja dainą, natos krenta ir užsidega klavišai.
- **🐢 Mokykis**: natos krenta ir sustoja, kol vaikas paspaus teisingą klavišą (šviečia ir rodo 👇).
- **🚀 Žaisk**: grojama kartu su tempu, taškai už tikslumą ir serijas 🔥.
- 1–3 žvaigždutės už dainą; žvaigždutės puošia eglutę pradžios ekrane (išsaugoma planšetėje).
- Kiekviena nata turi savo spalvą (Do raudona, Re oranžinė, Mi geltona...), vardai Do Re Mi arba C D E.
- Greičio slankiklis 40–120 %.
- Dainos: Trys varpeliai, Natų laipteliai, Skamba varpeliai (Jingle Bells), O, eglute (O Tannenbaum),
  Linksmų Kalėdų! (We Wish You a Merry Christmas), Džiaukis, pasauli (Joy to the World), Tyli naktis (Silent Night) Varpelis (La Campanella, Paganini / Lisztas) ir Noktiurnas (Šopenas, op. 9 nr. 2).
  Visos melodijos yra viešosios nuosavybės, supaprastintos ir perkeltos į Do mažorą.

## Pianino prijungimas (Casio PX-S1100)
- **Android planšetė + Chrome**: veikia. Patikimiausia per USB laidą (USB-B → USB-C).
  Per Bluetooth: reikia Casio WU-BT10 adapterio ir programėlės „MIDI BLE Connect“ (prijungti joje, ne per Android Bluetooth nustatymus).
- **Kompiuteris su Chrome / Edge**: veikia per USB.
- **iPad**: Safari ir Chrome iPade MIDI nepalaiko. Galima groti ekrano klaviatūra arba naudoti naršyklę „Web MIDI Browser“.

## Kaip įkelti į GitHub Pages
1. Sukurkite naują viešą GitHub repozitoriją (pvz. `kaledu-pianinas`).
2. Įkelkite `index.html` (Add file → Upload files).
3. Settings → Pages → Branch: `main`, aplankas `/ (root)` → Save.
4. Po minutės programėlė bus adresu `https://<jūsų-vardas>.github.io/kaledu-pianinas/`.

Pastaba: Web MIDI veikia tik per `https://` (GitHub Pages tai turi).

## Naujos dainos pridėjimas
`index.html` faile, sąraše `SONGS`, užrašykite natas poromis „nata trukmė“, pvz. `C4 1 D4 1 E4 2`
(1 = ketvirtinė, 2 = pusinė, .5 = aštuntinė, `R` = pauzė).

## 🎤 Mano daina (savos dainos)
Pradžios ekrane spauskite **➕ Mano daina**. Melodiją galima pagroti pianinu (⏺ Įrašyti grojant, galima įjungti metronomą)
arba įrašyti natomis, pvz. `Do4 1 Re4 1 Mi4 2`. Daina išsaugoma tik toje planšetėje (naršyklės atmintyje), į GitHub ji nepatenka.
Taip galima mokytis ir autorių teisių saugomų dainų (pvz. „Last Christmas“) savo namuose, neskelbiant jų viešai.

### Natų atpažinimas iš garso
- **🎙 Klausytis mikrofonu**: paleiskite melodiją šalia planšetės (pvz. kitame telefone „Last Christmas easy piano tutorial“), po to spauskite ⏹.
- **📁 Atpažinti iš garso failo**: pasirinkite mp3, m4a, wav arba vaizdo įrašą.
- Geriausiai veikia, kai skamba viena melodija (pianinas, fleita, niūniavimas). Dainos su būgnais ir pritarimu atpažįstamos prastai.
- **⚪ Mažiau juodų klavišų**: perkelia melodiją taip, kad vaikams reikėtų spausti kuo daugiau baltų klavišų.
- Atpažintas natas galima pataisyti teksto lauke.

## ✋ Dešinė, kairė arba abi rankos
Pradžios ekrane pasirinkite **Ranka**: 👉 Dešinė (melodija), 👈 Kairė (bosas) arba 🙌 Abi.
Kairės rankos partija sudaroma automatiškai: kiekvieno takto pradžioje vienas boso garsas (akordo pagrindas).
Kai grojama viena ranka, kitos rankos partiją programėlė pagroja pati. Tai veikia ir su „Mano daina“.

## 🎼 Daina iš MIDI failo (abiem rankoms)
Pradžios ekrane spauskite **🎼 Iš MIDI failo** ir pasirinkite `.mid` failą. Programėlė pati atspėja, kuri partija yra melodija
(dešinė ranka), o kuri bosas (kairė ranka); abi galima pakeisti, o **🔊 Paklausyti pradžios** padeda patikrinti.
- **🙂 Lengva**: po vieną natą kiekvienai rankai, ilgos melodijos pauzės sutrumpinamos.
- **💪 Pilna**: visos pasirinktų partijų natos.
- **Mažiau juodų klavišų** perkelia dainą į patogesnę tonaciją.
- Būgnai praleidžiami, naudojamas vienas (ilgiausiai skambantis) tempas.

Daina išsaugoma tik toje planšetėje. Autorių teisių saugomų `.mid` failų į šią viešą repozitoriją nekelkite.
