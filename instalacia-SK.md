# Vorqul Panel – návod

Herné servery, webhosting, DNS, databázy a mail v jednom paneli.
Web a licencie: <https://vorqul.com> · Anglický popis: [README.md](README.md)

---

## 1. Inštalácia

Skopíruj súbory panela (`vorqul-panel.jar`, `scripts/`, `systemd/`) do `/opt/vorqul-panel` a spusti inštalátor:

```bash
cd /opt/vorqul-panel
sudo bash /opt/vorqul-panel/scripts/install.sh
```

Inštalátor vybaví všetko za teba: skontroluje a doinštaluje Javu 25, vytvorí používateľa `vorqul`, nastaví systemd službu, knižnice v `lib/`, práva (`vorqul-helper` + sudoers), otvorí porty a vypíše odkaz na prvé prihlásenie. Služby, ktoré už na serveri bežia (nginx, Apache, PHP, MariaDB, Postfix, Dovecot…), nechá na pokoji.

Ak chceš bez otázok:
```bash
sudo YES=1 bash /opt/vorqul-panel/scripts/install.sh
```

---

## 2. Prvé prihlásenie

1. Otvor odkaz, ktorý vypísal inštalátor (`http://<ip-servera>:8765/setup?token=…`).
   Ak si ho stratil, vypíše ho `sudo vorqulctl setup-url`.
2. Vytvor účet administrátora (sprav to hneď, odkaz platí 1 hodinu od štartu).
3. V **Nastavenia → Účet** zapni dvojfaktorové overenie (2FA) a ulož si záložné kódy.
4. Na stránke **Licencia** zadaj licenčný kľúč a doménu.

Všetky ďalšie nastavenia (moduly, domény, používatelia, webhooky, zálohy) spravíš priamo v prehliadači. Konfiguračný súbor `/opt/vorqul-panel/vorqul-panel.conf` netreba ručne upravovať.

---

## 3. Aktualizácia

Konfigurácia, databáza ani bežiace herné servery sa pri aktualizácii nezmažú.

1. Nahraj nový `vorqul-panel.jar` do `/tmp/vorqul-panel.jar` *(nie priamo cez bežiaci súbor v `/opt/vorqul-panel/`, lebo `vorqulctl` si ho vymení sám a zálohuje starý)*.
2. Spusti aktualizáciu:
   ```bash
   sudo vorqulctl update /tmp/vorqul-panel.jar
   ```
   *(Príkaz bezpečne vymení JAR v `/opt/vorqul-panel/`, rozbalí z neho nové skripty a systemd súbory, obnoví knižnice aj helper a reštartuje panel. Ak sa nová verzia nespustí, automaticky vráti starú.)*
3. Ak niečo z toho zlyhá alebo aktualizuješ ručne cez `install.sh`, dobehni ešte:
   ```bash
   sudo vorqulctl fix-priv
   sudo vorqulctl fix-libs
   sudo systemctl restart vorqul-panel
   ```
4. V paneli otvor **Self-check** a over, že všetky kontroly sú zelené.

---

## 4. Najčastejšie príkazy

| Príkaz | Čo robí |
|---|---|
| `sudo vorqulctl status` / `restart` / `stop` | stav a ovládanie panela |
| `sudo vorqulctl logs follow` | živý log panela (`logs err` pre chyby) |
| `sudo vorqulctl update /tmp/vorqul-panel.jar` | aktualizácia panela |
| `sudo vorqulctl fix-priv` | obnoví `vorqul-helper`, sudoers a systemd práva |
| `sudo vorqulctl fix-libs` | znovu stiahne knižnice v `/opt/vorqul-panel/lib/` |
| `sudo vorqulctl modules [games\|web\|mail on\|off]` | zapne alebo vypne celý modul aj s právami na serveri |
| `sudo vorqulctl setup-url` / `reset-admin` | odkaz na prvé prihlásenie alebo obnovu admin účtu |
| `sudo vorqulctl backup` | záloha konfigurácie a dát panela |
| `sudo vorqulctl uninstall [--purge-data]` | odinštalovanie (`--purge-data` zmaže aj dáta) |

Diagnostika pri problémoch:
```bash
sudo bash /opt/vorqul-panel/scripts/vorqul-doctor.sh /opt/vorqul-panel
```

---

## 5. Čo všetko panel vie

- **Herné servery:** 240+ šablón (Minecraft, Hytale, Steam/Source hry, Rust, Valheim, ARK, Enshrouded, boti, AI servery), živá konzola, WebFTP (drag-and-drop, zip, oprava práv), automatické aktualizácie, analýza pádov, zálohy, SFTP účet na každý server a limity pamäte/CPU cez cgroup v2. Detail servera zobrazuje len karty a nastavenia, ktoré patria k danému typu servera.
- **Webhosting a DNS:** nginx aj Apache s kontrolou konfigurácie pred reloadom, Let's Encrypt HTTPS (certbot aj acme.sh vrátane Cloudflare DNS), viac verzií PHP a Node.js vedľa seba, Git deploy, staging, ochrana priečinka heslom, databázy (MariaDB, PostgreSQL, Redis, MongoDB…), BIND9 DNS + obojsmerná synchronizácia s Cloudflare.
- **Mailový server:** Postfix, Dovecot (s kvótami schránok), Rspamd (DKIM, antispam), aliasy, catch-all, Sieve pravidlá (preposielanie a Out of Office s dátumom konca), Roundcube webmail a kontrola doručiteľnosti.
- **Bezpečnosť a monitoring:** firewall (nftables/UFW/firewalld), fail2ban, CrowdSec, ClamAV/antivírus, 2FA + záložné kódy, passkeys, Google/Discord prihlásenie, monitoring služieb s verejnou `/status` stránkou, upozornenia (Discord, e-mail, Telegram) a šifrované externé zálohy (S3, SFTP, Google Disk cez rclone).

---

## 6. Mail na viac domén (Let's Encrypt TLS)

Na jednom serveri môžeš mať ľubovoľný počet domén a schránok (napr. `info@domena1.sk` aj `info@domena2.sk`). Pošta sa ukladá oddelene v `/var/vmail/<doména>/<používateľ>/Maildir`, každá doména má vlastný DKIM kľúč a prihlasuje sa celou e-mailovou adresou.

Postfix a Dovecot používajú jeden hlavný Let's Encrypt certifikát pre hlavný mailový hostname (napr. `mail.hlavna-domena.sk`), ktorý sa sám obnovuje. Pre každú ďalšiu doménu urob len tieto 3 kroky:

1. Pridaj doménu na stránke **Mail** a klikni na vygenerovanie jej **DKIM** kľúča.
2. V DNS pre túto doménu nasmeruj **MX** na `10 mail.hlavna-domena.sk` a pridaj SPF (`v=spf1 mx ~all`), DKIM a DMARC.
3. V mailovom klientovi (Thunderbird, mobil, Roundcube) zadaj ako IMAP/SMTP server `mail.hlavna-domena.sk` a ako prihlasovacie meno celú adresu (`info@domena2.sk`).

Jeden spoločný mailový hostname je najlepšia prax, lebo jedna IP adresa má len jeden PTR (reverzný DNS) záznam. Ten nastav u poskytovateľa servera na `mail.hlavna-domena.sk`.

---

## 7. Dôležité cesty a porty

- **Panel, konfigurácia a dáta:** `/opt/vorqul-panel/` (`vorqul-panel.conf`, `data/`, `logs/`, `lib/`)
- **Panel:** `8765/tcp` (za reverzným proxy ho nechaj zvonku zatvorený) · **SFTP:** `8766`, `8767/tcp`
- **Web:** `80`, `443/tcp` · **Mail:** `25`, `465`, `587`, `143`, `993`, `4190/tcp` · **DNS:** `53/tcp+udp`
