**\# Hanvold-fortune**


**Intro:   
Et lite tulleskript med sitater fra Jan Kaleb Hanvold gjennom MOTD-funksjonen til linux  
**

**Hvor er .dat-filen?   
Merk at janhanvold.dat ikke ligger i repoet. Den mekkes med strfile i steg 3 nedenfor.**


**Filer:**

**janhanvold: sitatfil, kilden**

**99-janhanvold: MOTD-skriptet**

**Readme.md: denne filen  
  
1: Installasjon:**

På serveren, etter logget inn:

linux: 

```
sudo apt install fortune-mod
```

hva er dette? det installerer fortune-programmet fra pakkedistrubutøren apt. den trenger jeg for å kjøre sitatene.


last også ned anarchist-sitater for å teste det:

```
sudo apt install fortune-anarchism
```

Hva er dette? Det er en egen database med sitater fra anarkister. Vi laster den ned for å teste litt funksjoner. 

Kjør kommandoen fortune  og se hva som skjer

Du skal få en fortune, et tilfeldig sitat

Kjør fortune anarchism og se hva som skjer

Du skal få sitater fra kjente anarkister

Du kan få anarkistsitater fra bare å kjøre fortune, fordi de ligger nå i samme mappen. Prøv det og se.   
  
Installasjonen av fortune-mod installerte også strfile som lager .dat-filen fra tekstfilen, mer om det straks.

2: **Kilden**: lag så en sitatfil som du kaller janhanvold med nano:

```
$ nano janhanvold
```

Stapp inn dine sitater med % som skille mellom sitatene, sånn:

```
  
Halleluja, Amen!  
 -- Jan Kaleb Hanvold  
%  
Himlen skal lønne deg økonomisk. Børskrakket knekte meg. Vi er i desperat behov av flere partnere.  
-- Jan Kaleb Hanvold  
%
```

når du er fornøyd, Ctrl+O, Ctrl+x og sjekk at filen er der. 

```
$ dir  
 janhanvold 
```


**3: Indeksen**

Her kommer strfile inn i bildet. Den må du nå bruke for å indeksere janhanvold og lage en egen fil, janhanvold.dat som lager en liten tabell med tall hvor hvert tall representerer et sitat.

Kjør strfile ~/janhanvold, og sjekk at filen er laget:

```
$ strfile janhanvold   
"janhanvold.dat" created  
There were 8 strings  
Longest string: 193 bytes  
Shortest string: 42 byte  
  
$ dir  
 janhanvold  janhanvold.dat
```

4: **Systemplassering**

Selve sets med fortunes lever i /usr/share/games/fortunes, sjekk selv:  



/usr/share/games/fortunes $ ls -l

total 316-rw-r--r-- 1 root root 188744 Dec 10  2025 anarchism  
-rw-r--r-- 1 root root   4196 Dec 10  2025 anarchism.dat  
-rw-r--r-- 1 root root  24516 Mar  1  2026 fortunes  
-rw-r--r-- 1 root root   1752 Mar  1  2026 fortunes.dat  
lrwxrwxrwx 1 root root      8 Mar  1  2026 fortunes.u8 -\> fortunes  
-rw-r--r-- 1 root root  53590 Mar  1  2026 literature  
-rw-r--r-- 1 root root   1076 Mar  1  2026 literature.dat  
lrwxrwxrwx 1 root root     10 Mar  1  2026 literature.u8 -\> literature  
-rw-r--r-- 1 root root  20294 Mar  1  2026 riddles  
-rw-r--r-- 1 root root    540 Mar  1  2026 riddles.dat  
lrwxrwxrwx 1 root root      7 Mar  1  2026 riddles.u8 -\> riddles  

```

Du må få over janhanvold og janhanvold.dat, fortune trenger både teksten og indeksen for å funke. bruk cp:


```
sudo cp ~/janhanvold ~/janhanvold.dat /usr/share/games/fortunes/
```



5: **Test:** skriv `fortune janhanvold` flere ganger for å bekrefte at det funker:


```
$ fortune janhanvold  
Spesielt etter at jeg døde og kom tilbake til livet i 2023, og har levd med nyresvikt og andre komplikasjoner, ser jeg fremover og tror at det beste ligger foran meg.  
-- Jan Kaleb Hanvold  
$ fortune janhanvold  
Alright at folk kaller meg Jesus-Yap. Penger er et tegn på suksess. Gud vil at vi skal ha suksess.  
-- Jan Kaleb Hanvold 
```

6: **MOTD-skriptet**:

message-of-the-day er en egen ting som lever i `/etc/update-motd.d/,sjekk selv:`

```
`$   
cd /etc/update-motd.d  
$ ls -l  
total 56  
-rwxr-xr-x 1 root root 1220 Apr 20  2026 00-header  
-rwxr-xr-x 1 root root 1151 Apr 20  2026 10-help-text  
lrwxrwxrwx 1 root root   46 Aug 26 07:01 50-landscape-sysinfo -\> /usr/share/landscape/landscape-sysinfo.wrapper  
-rwxr-xr-x 1 root root 5023 Apr 20  2026 50-motd-news  
-rwxr-xr-x 1 root root   80 Jun 18 16:01 85-fwupd  
-rwxr-xr-x 1 root root  218 Mar 17  2025 90-updates-available  
-rwxr-xr-x 1 root root  296 Mar 17  2025 91-contract-ua-esm-status  
-rwxr-xr-x 1 root root  378 Aug 24 16:05 91-release-upgrade  
-rwxr-xr-x 1 root root  165 Mar 27  2026 92-unattended-upgrades  
-rwxr-xr-x 1 root root  379 Mar 17  2025 95-hwe-eol  
-rwxr-xr-x 1 root root  142 Mar 17  2025 98-fsck-at-reboot  
-rwxr-xr-x 1 root root  111 Apr 16  2026 97-overlayroot  
-rwxr-xr-x 1 root root  144 Mar 17  2025 98-reboot-required`
```

lag her en ny fil med sudo nano 99-janhanvold. Vi velger 99, fordi vi vil at vårt sitat skal dukke opp sist. I den filen skriver du

```
`  
\#!/bin/sh`

`/usr/games/fortune janhanvold  
`
```

og lagre innholdet som 99-janhanvold. `\#!/bin/sh forklarer at resten av filen skal leses i sh.`

`usr/games/fortune janhanvold/ peker på programmet som skal kjøres, med full sti, fordi MOTD-skript kjører i et minimalt miljø og PATH-listen er kortere. Manglende PATH vil gi feilkode. `

7: **Kjørerett**

nå må du gjøre filen kjørbar slik at fila eies av root. Kommandoen er `sudo chmod +x 99-janhanvold. MOTD-systemet nekter å kjøre filer uten kjørerett, uansett om innholdet er riktig Sjekk at riktig etter endring:  `

```
`  
$ sudo chmod +x 99-janhanvold  
$ ls -l  
-rwxr-xr-x 1 root root  144 Mar 17  2025 98-reboot-required  
-rwxr-xr-x 1 root root   41 Dec 16 14:30 99-janhanvold  
`
```


8: **Innloggingstest**:


logg inn og ut og se om det funker. Hvis det ikke kommer opp, kan det være en cachefeil. Prøv sudo rm /run/motd.dynamic og prøv igjen



## Kilder  


Sitatene er hentet fra Visjon Norges egne publikasjoner.   
Merk at Hanvold byttet mellomnavn fra Kaare til Kaleb på sin 75-årsdag, derfor står Kaleb i alle attribusjoner: [https://visjonnorge.com/nor/2026/11/30/jan-kaleb-hanvold-2027-blir-gjennombruddets-ar/](https://visjonnorge.com/nor/2026/11/30/jan-kaleb-hanvold-2027-blir-gjennombruddets-ar/)


