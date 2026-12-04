\# SIP – WebRTC gateway (VoIP I)



Semestrální projekt do předmětu \*\*VoIP I\*\* (FEI, VŠB-TU Ostrava).



\- \*\*Autor:\*\* Jakub Galia (`GAL0206`)

\- \*\*Téma č. 3:\*\* SIP – WebRTC gateway

\- \*\*Přidělená varianta:\*\* Kombinace prohlížeče (\*\*Chrome / Firefox\*\*) × kodek (\*\*Opus / G.711 A-law\*\*) k ověření end-to-end VoIP spojení a analýzy šifrování mediálního toku

\- \*\*Webová dokumentace (GitHub Pages):\*\* https://kubalgia2004-tech.github.io/voip-sip-webrtc-gateway/

\- \*\*Záložní demo video (YouTube, neveřejné):\*\* https://youtu.be/ZmI2mHDr5bs



\## Struktura repozitáře



\- `index.html` – kompletní webová dokumentace projektu (všech 7 povinných sekcí, analýza dat z `tshark`, galerie screenshotů, odkazy na důkazový balíček)

\- `configs/` – konfigurační soubory Asterisk PJSIP (`pjsip.conf`, `http.conf`, `rtp.conf`, `extensions.conf`)

\- `client/` – vlastní WebRTC klient v HTML/JS postavený na knihovně JsSIP (`index.html`)

\- `img/` – screenshoty všech 4 testovacích hovorů (`chrome-opus.jpg`, `chrome-G711.jpg`, `firefox-opus.jpg`, `firefox-G711.jpg`)

\- `captures/` – originální záznamy síťového provozu zachycené na bráně přes `tcpdump` (`capture\_chrome\_opus.pcap`, `capture\_chrome\_g711.pcap`, `capture\_firefox\_opus.pcap`, `capture\_firefox\_g711.pcap`)



\## Přehled naměřených výsledků (`tshark`)



| Kombinace (linka → 1002) | SDP payload | RTP rámec | Tok RTP (50 pps) | SRTP rámec (WebRTC) | Jitter RTP (průměr) | Ztrátovost RTP |

| :--- | :---: | :---: | :---: | :---: | :---: | :---: |

| \*\*Chrome + Opus\*\* (`1001`) | `111 opus/48000/2` | 111,0 B | 44,4 kbps | 122,9 B (IPv4) / 138,8 B (IPv6) | 0,32 / 0,15 ms | 0,0 % / 0,9 %\* |

| \*\*Chrome + G.711 A-law\*\* (`1011`) | `8 PCMA/8000` | 220,0 B | 88,0 kbps | 226,5 B (IPv4) / 249,9 B (IPv6) | 0,24 / 0,31 ms | 0,0 % / 0,9 %\* |

| \*\*Firefox + Opus\*\* (`1001`) | `109 opus/48000/2` | 118,3 B | 47,3 kbps | 148,1 B (IPv6) | 0,80 / 0,55 ms | 0,0 % / 0,0 % |

| \*\*Firefox + G.711 A-law\*\* (`1011`) | `8 PCMA/8000` | 220,0 B | 88,0 kbps | 248,3 B (IPv6) | 0,77 / 0,37 ms | 0,0 % / 0,0 % |



\*\\\*4 pakety u Chrome odpadly pouze při iniciálním náběhu ICE/DTLS; během hovoru byla ztrátovost 0 %.\*



\## Klíčová zjištění



\- \*\*Překlad šifrování na bráně:\*\* Mezi prohlížečem a Asteriskem probíhá šifrovaná signalizace \*\*WSS/TLS (port 8089)\*\*, \*\*STUN/ICE\*\*, \*\*DTLSv1.2 handshake\*\* a přenos nečitelných šifrovaných paketů \*\*SRTP\*\*. Mezi Asteriskem a MicroSIP teče otevřený \*\*SIP/UDP (port 5060)\*\* a dekódovatelný \*\*RTP\*\*.

\- \*\*Úspora pásma:\*\* Kodek \*\*Opus\*\* spotřeboval o \*\*46–50 % méně dat\*\* než G.711 A-law při 6× vyšší vzorkovací frekvenci (48 kHz vs. 8 kHz).

\- \*\*Rozdíl Chrome vs. Firefox:\*\* Odlišný dynamický payload type pro Opus (`111` vs. `109`), odlišný průběh ICE (dual-stack IPv4/IPv6 u Chrome vs. čisté IPv6 u Firefoxu) a jedna 1s retransmise `DTLS Client Hello` u Firefoxu.

