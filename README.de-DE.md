# The No Anthropic License (No-Anthropic-Lizenz)

**Version 1.0 · Dezember 2026**

Eine kurze permissive Softwarelizenz: der Text der MIT-Lizenz, wortgetreu
beibehalten, plus genau einer zusätzlichen Bedingung — **die Lizenz wird
nicht an Anthropic oder mit Anthropic verbundene Unternehmen erteilt.**

Dieses Repository wird als Lizenzvorschlag und Entwurfstext veröffentlicht.
Es stellt keine Rechtsberatung dar.

**Sprachen / Languages:**
[English](README.md) ·
[简体中文](README.zh-CN.md) ·
[日本語](README.ja-JP.md) ·
[한국어](README.ko-KR.md) ·
[Español](README.es-ES.md) ·
[Deutsch](README.de-DE.md) ·
[Français](README.fr-FR.md) ·
[Русский](README.ru-RU.md)

*Das englische README ist maßgeblich; Übersetzungen dienen der Lesbarkeit
und sind unverbindlich. Der maßgebliche Lizenztext ist das englische
`LICENSE`.*

---

## Überblick

| | |
|---|---|
| **Maßgeblicher Text** | [`LICENSE`](LICENSE) — MIT-Lizenz wortgetreu + eine ergänzte Bedingung |
| **Zweiter Text** | [`APACHE-2.0-VARIANT.txt`](APACHE-2.0-VARIANT.txt) — Apache-2.0-basierte Variante mit derselben Bedingung als Abschnitt 10 |
| **Wortgetreue Grundtexte** | [`MIT-LICENSE.txt`](MIT-LICENSE.txt), [`upstream/MIT.txt`](upstream/MIT.txt), [`upstream/APACHE-2.0.txt`](upstream/APACHE-2.0.txt) |
| **Typ** | Permissive Lizenz mit Nutzungsausschluss zu Lasten einer namentlich benannten Partei |
| **Open-Source-Status** | Kein Open Source nach der OSI-Definition (siehe [Rechtsstellung](#rechtsstellung)) |
| **Empfohlene Kennung** | `LicenseRef-NoAnthropic` (entsprechend der SPDX-Praxis für individuelle Lizenzen) |

## Hintergrund

Das Recht der Softwareautoren, Bedingungen daran zu knüpfen, *wer* ihre
Software nutzen darf, ist umstritten, aber die Praxis hat eine lückenlose
Linie: die „The Software shall be used for Good, not Evil"-Klausel der
JSON License, die Hippocratic License, verschiedene
„keine militärische Nutzung"- und „keine Polizeinutzung"-Lizenzen sowie die
jüngste Welle großer Open-Source-Projekte, die zu nutzungsbereichs- oder
wettbewerberbezogenen Beschränkungen gewechselt sind.

Dieser Vorschlag führt diese Praxis in ihrer direktesten Form fort. Er
formuliert eine einzige Bedingung in üblicher Lizenzsprache und sonst
nichts: Anthropic — das KI-Unternehmen — und mit ihm verbundene
Gesellschaften erhalten keine Rechte; alle übrigen Empfänger erhalten die
standardmäßigen MIT-Permissions.

Zwei Gestaltungsentscheidungen verdienen ausdrückliche Erwähnung:

1. **Der Ausschluss trifft Unternehmen, nicht Personen.** Der Text erlaubt
   natürlichen Personen, die bei einer ausgeschlossenen Gesellschaft
   beschäftigt sind, die Nutzung für eigene Projekte außerhalb des Rahmens
   ihrer Beschäftigung und nicht namens oder auf Weisung dieses Arbeitgebers.
   Kollektive Individualhaftung ist nicht beabsichtigt; der Ausschluss wirkt
   gegen die juristische Person.
2. **Die Einräumung ist nicht wäschbar.** Empfänger dürfen die Software auf
   Grundlage dieser Lizenz nicht an ausgeschlossene Parteien unterlizenzieren,
   übertragen oder anderweitig bereitstellen; die Bedingung läuft mit jeder
   Kopie und jedem abgeleiteten Werk mit.

## Die zusätzliche Bedingung

Alles Übrige in `LICENSE` ist die wörtliche MIT-Lizenz. Dies ist die
einzige ergänzte Bedingung (unverbindliche Übersetzung; maßgeblich ist der
englische Text):

> **AUSGESCHLOSSENE PARTEIEN.** Ungeachtet der oben erteilten Genehmigung
> wird Anthropic oder einer ausgeschlossenen Partei weder ausdrücklich noch
> stillschweigend ein Recht oder eine Lizenz an der Software eingeräumt.
>
> „**Anthropic**" bedeutet Anthropic, PBC, jede unter dem Namen „Anthropic"
> tätige Einheit sowie jede Rechtsnachfolgerin des gesamten oder
> im Wesentlichen gesamten Geschäfts, Vermögens oder Goodwills.
>
> „**Ausgeschlossene Partei**" bedeutet (a) Anthropic und (b) jede
> juristische Person, die Anthropic kontrolliert, von Anthropic kontrolliert
> wird oder der gemeinsamen Kontrolle mit Anthropic untersteht.
>
> Eine ausgeschlossene Partei darf die Software oder Teile davon zu keinem
> Zweck nutzen, vervielfältigen, bearbeiten, verbinden, veröffentlichen,
> verbreiten, unterlizenzieren, verkaufen oder die oben eingeräumten Rechte
> anderweitig ausüben. Jede angebliche Ausübung dieser Rechte durch eine
> ausgeschlossene Partei ist nichtig. Kein Empfänger der Software darf ihr
> die Software nach Maßgabe dieser Lizenz an eine ausgeschlossene Partei
> unterlizenzieren, übertragen oder anderweitig bereitstellen. Diese
> Bedingung läuft mit jeder Kopie und jedem abgeleiteten Werk der Software
> mit.
>
> Dieser Absatz schließt Unternehmen aus, nicht Menschen. Eine natürliche
> Person darf die Software für eigene Projekte nutzen, auch wenn sie bei
> einer ausgeschlossenen Partei beschäftigt oder beauftragt ist, sofern die
> Nutzung außerhalb des Rahmens ihrer Arbeit für diese Partei erfolgt und
> nicht in deren Namen oder auf deren Anweisung geschieht.

In der Apache-2.0-Variante steht dieselbe Bedingung als **Abschnitt 10**,
ausgelegt auf Wiederverwendung der Definitionen von „Legal Entity" und
„control" aus dem Apache-eigenen Abschnitt 1.

## Repository-Aufbau

```
no-anthropic-license/
├── LICENSE                     The No Anthropic License v1.0 (MIT-Basis) — maßgebliche Bedingungen (englisch)
├── MIT-LICENSE.txt             MIT-Lizenz, wortgetreuer Grundtext
├── APACHE-2.0-VARIANT.txt      The No Anthropic License, Apache-2.0-basierte Variante
├── README.md                   Englische Einführung (maßgeblich)
├── README.zh-CN.md             Vereinfachtes Chinesisch
├── README.ja-JP.md             Japanisch
├── README.ko-KR.md             Koreanisch
├── README.es-ES.md             Spanisch
├── README.de-DE.md             Diese Datei
├── README.fr-FR.md             Französisch
├── README.ru-RU.md             Russisch
└── upstream/
    ├── MIT.txt                 Offizieller MIT-Text, unmodifiziert, zum Vergleich
    └── APACHE-2.0.txt          Offizieller Apache-2.0-Text, unmodifiziert, zum Vergleich
```

Zwei Hinweise zu Benennung und Erkennung:

- Der Apache-basierte Text wird — wie von der Apache Software Foundation für
  modifizierte Fassungen ihrer Lizenz verlangt — unter anderem Namen
  veröffentlicht.
- Das Lizenz-Badge von GitHub erkennt nur vorbestehende Lizenztexte. Der
  neue Text in `LICENSE` wird daher als „Other" gemeldet; das Badge zeigt
  wegen des beigepackten wortgetreuen Grundtextes (`MIT-LICENSE.txt`) MIT
  an. Maßgebliche Einräumung ist in jedem Fall die Datei `LICENSE`.

## Verwendung der Lizenz

1. [`LICENSE`](LICENSE) (oder die Apache-Variante) ins eigene Repository
   übernehmen.
2. `<year>` und `<copyright holders>` ersetzen.
3. Im README einen Hinweis aufnehmen, beispielsweise:

   > Dieses Projekt steht unter der
   > [No Anthropic License v1.0](https://github.com/QPerKz888/no-anthropic-license)
   > (adaptiert von der MIT-Lizenz). Eine Nutzung durch Anthropic und
   > verbundene Unternehmen ist nicht gestattet.

Als maschinenlesbare Kennung kann `LicenseRef-NoAnthropic` angegeben werden,
gemäß SPDX-Praxis für individuelle Lizenztexte.

## Quellenangabe

- `LICENSE` ist **adaptiert von der MIT-Lizenz**
  (https://opensource.org/license/mit/).
- `APACHE-2.0-VARIANT.txt` ist **adaptiert von der Apache License,
  Version 2.0** (https://www.apache.org/licenses/LICENSE-2.0).
- Die offiziellen Texte liegen unter `upstream/` unbearbeitet bei; jede
  Abweichung ist direkt vergleichbar.

## Rechtsstellung

Ohne Ratschlag, nüchtern benannt:

- Nach der Open Source Definition (Kriterium 5, „No Discrimination Against
  Persons or Groups", und Kriterium 6) ist dies **keine
  Open-Source-Lizenz**. Zutreffende Beschreibung: permissive
  Source-Available-Lizenz mit Ausschluss einer namentlich benannten Partei.
- Derartige Zusatzbedingungen sind bei kombinierter Weitergabe mit
  Copyleft-Lizenzen regelmäßig inkompatibel; nachgelagerte GPL-Projekte
  können Software unter dieser Lizenz nicht übernehmen.
- Die Durchsetzbarkeit eines namentlichen Ausschlusses ist
  rechtsordnungsabhängig und gerichtlich ungeprüft. Wer sich praktisch
  darauf stützen will, hole anwaltlichen Rat.
- Dieses Repository zeigt die Ausformulierung einer solchen Bedingung; es
  besteht keinerlei Verbindung zu oder Billigung durch Anthropic, die Apache
  Software Foundation, die MIT-Rechtsinhaber oder die OSI. Namensnennungen
  sind referenzieller Art.
