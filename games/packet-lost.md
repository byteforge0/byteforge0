# 🟢 Packet Lost

**Ein interaktiver Helpdesk-Fall** · 3 Entscheidungen · ca. 2 Minuten

> **08:57 Uhr · Ticket #404**  
> „In drei Minuten beginnt meine Präsentation. Das Intranet lädt auf meinem Laptop nicht mehr. Auf dem Rechner neben mir geht’s. Kannst du kurz schauen?“

Dein Ziel ist, die Ursache mit **drei Prüfungen** zu finden. Klappe pro Runde eine Aktion auf. Wenn du eine Sackgasse erwischst, zählst du eine zusätzliche Prüfung und versuchst es noch einmal.

## 01 · Wo fängst du an?

<details>
<summary>🖨️ Den Standarddrucker prüfen</summary>

Der Drucker hat Toner. Das ist für sich genommen schon ein kleines Wunder. Zum Intranet weißt du jetzt genauso viel wie vorher.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

<details>
<summary>💻 Die IP-Konfiguration beider Rechner vergleichen</summary>

Beide Geräte hängen im selben LAN. Du vergleichst die aktiven Ethernet-Adapter.

| Einstellung | Laptop | Nachbar-PC |
| --- | --- | --- |
| IPv4 | 192.0.2.42 | 192.0.2.43 |
| Präfix | /24 | /24 |
| Gateway | 192.0.2.1 | 192.0.2.1 |
| DNS-Server | **192.0.2.99** | **192.0.2.53** |

Die DNS-Server unterscheiden sich. Ob das den Fehler erklärt, musst du noch prüfen.

**Weiter zu Runde 02.**

</details>

<details>
<summary>🌐 Den Status des Internetanbieters prüfen</summary>

Keine Störung gemeldet. Das Intranet läuft im lokalen Netz. Selbst ein kompletter Internetausfall würde den Unterschied zwischen den beiden Rechnern kaum erklären.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

## 02 · Welche Prüfung grenzt den Fehler ein?

<details>
<summary>📡 Das Gateway anpingen</summary>

Vier Antworten in weniger als einer Millisekunde. Der Laptop erreicht den Router. Ob der Name des Intranets aufgelöst wird, bleibt offen.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

<details>
<summary>🔍 Denselben Namen bei beiden DNS-Servern abfragen</summary>

```text
> nslookup intranet.example 192.0.2.99
DNS request timed out.

> nslookup intranet.example 192.0.2.53
Name:    intranet.example
Address: 192.0.2.80
```

Der Laptop bekommt vom eingetragenen Server keine Antwort. Der andere Server liefert die erwartete Adresse.

**Weiter zu Runde 03.**

</details>

<details>
<summary>🕵️ Das Intranet im privaten Browserfenster öffnen</summary>

Wieder dieselbe Fehlermeldung. Ein Problem mit Cookies wird unwahrscheinlicher. Das private Fenster verwendet weiterhin dieselben DNS-Einstellungen.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

## 03 · Woher kommt die falsche Einstellung?

Laut Netzwerkdokumentation sollen alle Geräte in diesem LAN den DNS-Server 192.0.2.53 automatisch per DHCP erhalten.

<details>
<summary>⚙️ Die DNS-Einstellungen des aktiven Adapters prüfen</summary>

**Gefunden!** Die IP-Adresse wird automatisch bezogen, aber als DNS-Server ist noch 192.0.2.99 aus einer früheren Testumgebung manuell eingetragen.

Du stellst den DNS-Bezug auf automatisch zurück. Der Laptop zeigt jetzt 192.0.2.53 an. Die Namensauflösung funktioniert und die Kollegin öffnet das Intranet.

> **08:59 Uhr · Ticket geschlossen**  
> „Danke! Kannst du vielleicht noch kurz bleiben? Der Beamer …“

🏁 **Dein Ergebnis** · 3 Prüfungen = DNS-Profi · 4–5 = Solider Support · Ab 6 = Immerhin wissen wir, wie viel Toner noch da ist.

Zum erneuten Spielen die Antworten wieder zuklappen und nach oben scrollen.

</details>

<details>
<summary>🧹 Nur den lokalen DNS-Cache leeren</summary>

Der Cache ist leer. Die nächste Anfrage geht wieder an denselben nicht antwortenden Server. Die Ursache bleibt bestehen.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

<details>
<summary>🗂️ Die DHCP-Konfiguration auf dem Server nachlesen</summary>

Die DHCP-Option 006 enthält wie vorgesehen 192.0.2.53. Warum der Laptop einen anderen Wert verwendet, siehst du hier nicht.

**+1 Prüfung** · Wähle eine andere Aktion.

</details>

---

*Fiktives Szenario mit reservierten Beispieladressen. Alle Aktionen sind simuliert.*
