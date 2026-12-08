# Digitalna predstavitev muzejskih zbirk in razstav

## Namen projekta
Namen projekta je izdelava podatkovne baze za pregled muzejskih predmetov, avtorjev in razstav izbranega slovenskega muzeja.

## Funkcionalnosti
- Pregled in iskanje muzejskih predmetov.
- Pregled podatkov o avtorjih in zgodovinskih obdobjih.
- Pregled stalnih in občasnih razstav.
- Dodajanje in urejanje predmetov ter razstav.

## Opis baze
Podatkovna baza bo vsebovala tabele:
- **Muzejski predmet** – ime, tip in leto nastanka.
- **Avtor** – ime in priimek avtorja.
- **Zgodovinsko obdobje** – obdobje, v katerem je avtor ustvarjal.
- **Razstava** – ime, vrsta in trajanje razstave.
- **Predmet_Razstava** – povezovalna tabela med predmeti in razstavami.

En avtor je lahko povezan z več predmeti, posamezna razstava pa lahko vsebuje več predmetov. Predmet je lahko razstavljen na več različnih razstavah, zato jih povezujemo prek povezovalne tabele. Več avtorjev lahko pripada istemu zgodovinskemu obdobju.
