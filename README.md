# Projekt: Epideemia Otsustusmäng
**Autorid:** Anna Špakova ja Kelli Pilvet

See projekt õppeaine "Programmeerimine (LTAT.03.001)" jaoks.


## Projekti algversiooni kommentaarid

Meie koostöö on läinud sujuvalt. Me tegime iganädalasi kohtumisi, et vahetada mõtteid ja arutada mängu ning programmi struktuuri üle. Otsustusmängu loomise idee tuli Kellilt. Kuna Anna teab rohkem viiruste uurimise ja vaktsiinide tegemise kohta, siis ta kirjutas mängu loo. Ülejäänud ülesannetega, nagu otsustuspuu visualiseerimise ja programmeerimisega, tegelesime me mõlemad. Me tegelesime projektiga umbes kolm nädalat ning iganädalaselt meil kulus sellele umbes 8 tundi kokku.


mida edasi arendada:
- iga sammu juurde lisada illustreeriv pilt
- kirjutada kolmele lõpule pikemad kirjeldused
- lisada valikute juurde tekst, mis näitab, milliseid ressursse see valik võtab/annab, et mängija saaks otsuste tegemisel ressursse jälgida
- lisada algusesse sissejuhatav tekst ja juhend
- luua "alusta mängu uuesti" nupp
- kontrollida ja tasakaalustada ressursside süsteemi

Tehisaru osa:

Tehisintellekt oli peamiselt kasutatud tkinteri õppimiseks, kuna me mõlemad ei puutunud varem graafilise kasutajaliidese teegi kasutamisega kokku. Nii et mõnede käsude rakendamise mõistmiseks, seletamiseks ja loomiseks oli kasutatud ChatGPT. Samuti mõnede funktsioonide puhul, näiteks küsimuste vahel liikumiseks (def edasi()) ja lõpu/ressursside näitamiseks (näita_lõpu() ja näita_ressursse()), kuna sellised käsud nagu .grid_remove või .config olid meile teadmata. Aga nüüd võime need edasises töös ka kasutada. 

Beetaversiooni loomisel oli ChatGPT abikäeks mängu visuaalse poole kujundamisel. Näiteks ei teadnud me varem üldse, kuidas koodis värve määrata ega teksti tsentreerida. Kuid pärast projekti loomist tundub kõik juba loogiline. Beetaversiooni funktsioonides juba õnnestus kasutada varem õpitud funktsioonid nagu config(), grid() ja grid_remove() (funktsioonid näita_sissejuhatust(), alusta_mängu() ning alusta_uuesti()). Samuti soovitas ChatGPT sellist võtmesõna „global“, ilma milleta saaks ka programmi kirjutada, kasutades return-lauseid, kuid mis lihtsustas meie koodi(funktsioonid edasi(), näita_sissejuhatust() ning alusta_uuesti()).


# Mängu otsustuspuu
<img width="1821" height="202" alt="otsustuspuu" src="https://github.com/user-attachments/assets/6f230fba-7359-49f7-832e-68df947be0bb" />

