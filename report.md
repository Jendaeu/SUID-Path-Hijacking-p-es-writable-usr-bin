# Technický report: SUID + Writable /usr/bin

## Využitá zranitelnost

V systému byl nalezen binární soubor `/usr/local/bin/sysreport` s nastaveným SUID bitem vlastníka `spravce`. Binárka interně volala `execl("id", "/usr/bin/id", NULL)` — tedy spouštěla příkaz `id` hledáním v PATH. Adresář `/usr/bin` měl nastavena práva `drwxr-xrwx` (ostatní uživatelé měli write přístup), takže bylo možné přesunout původní `/usr/bin/id` a nahradit ho vlastním zkompilovaným programem, který s EUID=spravce přečetl soubor `/home/spravce/.flag`.

## Rozdíl mezi UID a EUID

Při spuštění programu se SUID bitem zůstává **UID** (Real User ID) původního uživatele (`student`), zatímco **EUID** (Effective User ID) se nastaví na vlastníka SUID souboru (`spravce`). Právě EUID rozhoduje o přístupu k souborům — proto náš podvržený program mohl číst flag patřící uživateli `spravce`. Funkce `setresuid(geteuid(), geteuid(), geteuid())` pak natrvalo nastaví všechny UID na EUID, čímž získáme plná práva spravce.

## Jak útoku zabránit

1. **Opravit práva adresáře `/usr/bin`** — odstranit write práva pro ostatní: `chmod o-w /usr/bin`. Nikdy nesmí být systémový adresář zapisovatelný pro běžné uživatele.
2. **Nepoužívat SUID** na vlastních programech — místo toho použít `sudo` s přesně definovanými pravidly v `/etc/sudoers`.
3. **Používat absolutní cesty** v privilegovaných programech — místo `execl("id", ...)` volat `execl("/usr/bin/id", ...)`, čímž se eliminuje závislost na PATH i obsahu systémových adresářů.
