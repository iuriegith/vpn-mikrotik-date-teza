# Date primare – WireGuard vs IPsec pe MikroTik RouterOS (teză de master, UTM, 2027)

Fișierele JSON brute ale măsurătorilor din teza de master „Evaluarea experimentală și optimizarea performanței protocoalelor WireGuard și IPsec în infrastructuri de rețea bazate pe MikroTik RouterOS” (Cobuscean Iurie, Universitatea Tehnică a Moldovei, conducător: Peca Ludmila, conf. univ., dr.). Tabelele sintetice extrase din aceste fișiere sunt date în Anexa F a tezei.

## Stand

- Router A: MikroTik CCR1009-8G-1S-1S+ (192.168.10.1); Router B: MikroTik RB850Gx2 (192.168.20.1); RouterOS 7.25.1.
- Generator de trafic: două laptopuri Ubuntu 26.04.1 LTS (nucleu 7.0.0-43-generic), iperf3 3.20.
- Faza A: laborator, legătură directă între routere, RFC 2544 adaptat (10–17.11.2026).
- Faza B: calea reală între două locații, RFC 6349 (29.11–02.12.2026).

## Serii

| Serie | Configurație |
|---|---|
| B0 | Laptopuri conectate direct (limita testerului) |
| B1 | Rutare IP prin ambele routere, fără tunel |
| T0 | Tunel IPIP necriptat (referință) |
| T1 | WireGuard (ChaCha20-Poly1305) |
| T2 | IPsec AES-128-CBC / SHA-256 |
| T3 | IPsec AES-256-CBC / SHA-256 |
| T4 | IPsec AES-128-GCM |

În Faza B seriile au sufixul `_FB`. `fwd` = sens A→B, `rev` = sens B→A.

## Conținutul depozitului

- `rezumate/` – fișierele-rezumat JSON ale fiecărei serii, care pot fi citite direct în browser (fără subfolderele `raw/`).
- `date_brute/vpn_results.zip` – arhiva completă (2 082 de fișiere, ~98 MB dezarhivat), inclusiv ieșirile iperf3 brute ale fiecărei probe.

Structura unei serii (în arhivă; în `rezumate/` lipsește doar `raw/`):

```
Faza A/<serie>/
  meta.json                 data, gazda, nucleu, versiuni iperf3 și RouterOS
  pmtu_precheck.json        PMTU verificat prin tunel
  throughput_summary.json   pragul UDP fără pierderi pe sens și dimensiune de cadru
  throughput_final.json     cele cinci probe de confirmare de 60 s la rata pragului
  latency.json              RTT sub sarcină (3 repetări × 20 de ping-uri)
  frameloss.json            pierderi de cadre pe trepte de sarcină
  backtoback.json           rafale fără pierderi
  recovery.json             recuperarea după suprasarcină
  fixedrate.json            debit fix (50/100/200 Mbit/s la 1280 B)
  cpu_*.json                încărcarea pe nucleu a routerelor, eșantioane la 1 s
  raw/                      ieșirile iperf3 (-J) ale fiecărei probe
Faza B/<serie>_FB/
  meta.json, path.json      parametrii căii: PMTU pe sens, RTT, BB
  throughput_summary.json   pragul UDP la cadrul maxim (o probă de confirmare de 30 s)
  tcp.json                  testele TCP: 1 și 16 fluxuri, 5 repetări × 60 s pe celulă
  raw/                      ieșirile iperf3 brute
Faza A/nic, Faza B/nic      contoarele interfeței de rețea a laptopului
```

## Numărul de rulări

- Faza A: fiecare serie a fost rulată o singură dată (T2 a fost reluată integral după o întrerupere; în rezumate se păstrează reluarea). Pragul fiecărui punct: o căutare binară cu probe de 10 s, apoi cinci probe de confirmare de 60 s.
- Faza B: fiecare serie a fost rulată o singură dată; T0_FB a fost rulată de două ori în aceeași zi (01.12.2026), iar `tcp.json` conține ambele rulări.

## Licență și citare

Date publicate sub licența CC BY 4.0 (fișierul LICENSE). La utilizare, citați teza și adresa acestui depozit (vezi CITATION.cff).
