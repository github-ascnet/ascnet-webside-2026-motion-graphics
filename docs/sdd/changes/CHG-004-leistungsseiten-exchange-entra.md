# CHG-004 – Leistungsseiten Exchange und Entra ID

| Feld | Inhalt |
|---|---|
| ID / Datum | CHG-004 / 07.12.2026 |
| Auftraggeber | Projektleitung ASCNET Solutions GmbH |
| Status | umgesetzt (BP-018 live seit 08.12.2026; BP-019 und BP-020 am 08.12.2026 freigegeben) |

## 1. Änderung (in einem Satz)

ascnet.ch erhält je eine eigene Seite für Exchange-Migration und für Entra ID / Active Directory, damit Google die beiden wichtigsten Leistungen einzeln finden kann; dazu kommen kleine SEO-Korrekturen.

## 2. Anforderung (Soll)

- Neu **REQ-055** (BP-018, umgesetzt): `/Pages/default.aspx` (Startseite der früheren Website) leitet mit 301 auf `/` weiter.
- Neu **REQ-027** (BP-019, Entwurf): Zwei indexierbare Leistungsseiten `/exchange-migration` und `/entra-id` mit den Texten aus §7, erreichbar über die Leistungskarten der Startseite.
- Abnahmekriterium BP-019: Beide Seiten liefern 200 mit eigenem Title (≤ 56 Zeichen), Description (145–160 Zeichen), Canonical, genau einer H1 und einem gültigen JSON-LD-Block; Sitemap mit sechs Adressen; je ein Link aus der Leistungskarte; 390 px ohne Überlauf; `npm test` und `npm run test:browser` bestanden; Lighthouse SEO 100.
- Nicht-Scope: Seiten für Power BI, Development und Teams; Blog; weitere Sprachen; neue Gestaltung (die Seiten nutzen das bestehende Layout der Rechtsseiten); Kalkulator, Formular, Dock. Das Intro wurde nachträglich aufgenommen (BP-020).

## 3. Betroffene Spezifikation

| Typ | ID | Wirkung |
|---|---|---|
| Anforderung | REQ-055 | neu (BP-018) |
| Anforderung | REQ-027 | neu (BP-019, in `project_plan.md` übernommen) |
| Anforderung | REQ-023, REQ-052, REQ-053 | ändert (Link in zwei Karten, Sitemap, Service-URLs) |
| Scope | `project_plan.md` §2 | „zusätzliche Leistungsseiten“ war ausgeschlossen; entfällt für diese zwei Seiten |
| Entscheidung | DEC-027 | neu |
| Entscheidung | DEC-016, DEC-018 | bleiben gültig, für die Leistungsseiten durch DEC-027 ergänzt |
| Entscheidung | DEC-028 | neu (kein Intro bei Direktlinks, ergänzt DEC-004) |
| Arbeitspaket | BP-018, BP-019, BP-020 | neu |
| Offener Punkt | OP-010 | gelöst (Indexierung geprüft) |
| Offener Punkt | OP-016 | entstanden und gelöst (Aussagen am 08.12.2026 bestätigt) |

## 4. Ist / Soll / Delta

| | Beschreibung | Beleg |
|---|---|---|
| Ist | Eine Inhaltsseite für vier Leistungsfelder. 121 Impressionen und 3 Klicks vom 14.10. bis 05.12.2026. Exchange und Entra ID kommen in den ausgewiesenen Suchanfragen nicht vor | Search-Console-Export vom 07.12.2026 (`docs/seo/`) |
| Soll | Je eine Seite zu Exchange und Entra ID / Active Directory | Auftrag 07.12.2026: „wichtiger ist Exchange und Entra ID“, Power BI „nicht wichtig“ |
| Delta | siehe BP-018 und BP-019 | – |

## 5. Konflikte und Entscheidungsbedarf

1. **Scope:** `project_plan.md` §2 schliesst zusätzliche Leistungsseiten aus. Die Freigabe von CHG-004 hebt das für diese zwei Seiten auf.
2. **Belegte Begriffe (DEC-016):** „Microsoft 365“, „Exchange Online“, „Cross-Forest“ und „Exchange-Migration“ stehen nicht in `src/skills.json`, aber im veröffentlichten LinkedIn-Profil. DEC-027 lässt das Profil für die Leistungsseiten als zweite Quelle zu.
3. **Nicht belegt:** **Exchange Server SE** steht in keiner der beiden Quellen. Ohne diesen Begriff verliert die Exchange-Seite ihren wichtigsten Anlass.
4. **Bewusst weggelassen:** Gruppenrichtlinien (GPO). Laut Profil gehörte deren Design im Active-Directory-Mandat ausdrücklich nicht zum Auftrag.

Fragen an die Projektleitung (OP-016), beantwortet am 08.12.2026: **F1 ja, F2 ja (alles bestätigt).** F3 entfällt, beide Seiten werden zusammen gebaut.

| Nr. | Frage | Betrifft |
|---|---|---|
| F1 | Bietet ASCNET den Wechsel auf **Exchange Server SE** an? | Exchange-Seite, Lead und 01–02 |
| F2 | Dürfen die anonymisierten **Projektbeispiele** so veröffentlicht werden, und stimmen sie? Bei Exchange: War es ein und derselbe Kunde? | beide Seiten, 04 |
| F3 | Ist die **Reihenfolge** Exchange vor Entra ID richtig, falls nicht beide Seiten gleichzeitig online gehen? | BP-019 |

## 6. Neue oder ersetzte Entscheidung

DEC-027, siehe `decisions.md`.

## 7. Seitentexte (freigegeben)

Die Texte in diesem Abschnitt sind so vorgesehen, wie sie auf der Seite stehen. `[F1]` und `[F2]` markieren Stellen, die von den Fragen in §5 abhängen; die Marken erscheinen nicht auf der Seite.

### 7.1 `/exchange-migration`

| Element | Text |
|---|---|
| Title | Exchange-Migration & Hybrid: Beratung Schweiz \| ASCNET |
| Description | Exchange 2016 und 2019 sind ohne Support. ASCNET plant und begleitet Ihre Migration auf Exchange SE, Hybrid oder Exchange Online, unabhängig und dokumentiert. |
| Kopfzeile | [ Leistung ] ( Exchange ) |
| H1 | Exchange-Migration *und Hybrid* |

**Lead** `[F1]`
Exchange 2016 und 2019 erhalten keine Sicherheitsupdates mehr. Wir planen und begleiten den Wechsel auf Exchange Server SE, in eine Hybrid-Umgebung oder zu Exchange Online.

**01 Warum jetzt**
- **Keine Updates mehr:** Der Support für Exchange 2016 und 2019 endete am 14. Oktober 2025, das kostenpflichtige Verlängerungsprogramm (ESU) im Oktober 2026. Microsoft bezeichnet beide Versionen als dauerhaft verwundbar.
- **Frist für Hybrid-Umgebungen:** Im April 2027 schaltet Microsoft die Schnittstelle EWS in Exchange Online ab. Stehen dann noch Server mit Exchange 2016 oder 2019, fallen Funktionen der Zusammenarbeit zwischen lokalen und Cloud-Postfächern dauerhaft aus.

**02 Drei Wege** `[F1]`
- **Exchange Server SE:** Die Postfächer bleiben in Ihrem Rechenzentrum. Passend, wenn Daten oder Fachanwendungen lokal bleiben müssen.
- **Hybrid:** Lokale Postfächer und Cloud-Postfächer arbeiten zusammen. Passend für einen schrittweisen Umzug.
- **Exchange Online:** Alle Postfächer liegen in Microsoft 365. Passend, wenn Sie keine eigenen Mailserver mehr betreiben wollen.

Welcher Weg passt, zeigt die Bestandsaufnahme. Wir verkaufen keine Lizenzen.

**03 Was wir übernehmen**
- **Bestandsaufnahme:** Server, Postfächer, öffentliche Ordner, Zertifikate, Mailfluss und angebundene Anwendungen
- **Konzept:** Zielarchitektur, Hochverfügbarkeit (DAG), Koexistenz und Rückfallebene
- **Hybrid-Einrichtung:** Entra Connect, OAuth, Connectoren, Load Balancer und Zertifikate
- **Migration:** Pilotgruppe, Migrationswellen und Stabilisierung danach
- **Zusammenführung:** mehrere Exchange-Organisationen in eine (Cross-Forest)
- **Automatisierung:** Postfächer anlegen, ändern und abbauen mit PowerShell und .NET

**04 Beispiel aus der Praxis** `[F2]`
Ein mittelgrosses Unternehmen in der Region Basel betrieb drei getrennte Exchange-Organisationen. Wir haben sie zu einer zentralen Umgebung zusammengeführt, mit Postfächern, öffentlichen Ordnern und angebundenen Fachanwendungen. Später folgten die Wechsel auf Exchange 2016 und 2019 und die Vorbereitung der Hybrid-Umgebung für Microsoft 365.

**05 Häufige Fragen**
- **Müssen wir in die Cloud?** `[F1]` Nein. Mit Exchange Server SE gibt es weiterhin eine unterstützte Version für den eigenen Betrieb.
- **Können wir während der Migration arbeiten?** Ja, das ist das Ziel. Alte und neue Umgebung laufen eine Zeit lang parallel. Nötige Unterbrüche stehen vorher im Konzept.
- **Was kostet eine Migration?** Das hängt von Umfang und Ausgangslage ab. Einen ersten Richtwert gibt der [Preis-Kalkulator](/#preise), eine Aufwandschätzung erhalten Sie nach der Bestandsaufnahme.

**Abschluss**
Welche Exchange-Version läuft bei Ihnen? Schreiben Sie uns Version, Anzahl Postfächer und Ihr Ziel. [Kontakt aufnehmen](/#kontakt) · [So gehen wir vor](/#vorgehen) · [Entra ID und Active Directory](/entra-id)

### 7.2 `/entra-id`

| Element | Text |
|---|---|
| Title | Entra ID & Active Directory: Beratung Schweiz \| ASCNET |
| Description | Entra ID und Active Directory aus einer Hand: Tenant-Aufbau, Entra Connect, Conditional Access, MFA, SSO und die Zusammenführung von Forests. ASCNET, Zug. |
| Kopfzeile | [ Leistung ] ( Identity ) |
| H1 | Entra ID *und Active Directory* |

**Lead**
Wir bauen Entra-ID-Umgebungen auf, verbinden sie mit Ihrem Active Directory und sichern die Zugänge ab. Das Ziel: ein Konto pro Person, klare Rechte und nachvollziehbare Änderungen.

**01 Wann wir helfen**
- Microsoft 365 soll eingeführt werden, aber die Identitäten sind noch nicht bereit.
- Nach einer Fusion bestehen mehrere Active-Directory-Umgebungen nebeneinander.
- Die Synchronisation mit Entra ID erzeugt doppelte oder fehlerhafte Konten.
- Ein- und Austritte werden von Hand erledigt, und alte Konten bleiben bestehen.

**02 Was wir übernehmen**
- **Entra-ID-Tenant:** Aufbau von Grund auf oder Überprüfung eines bestehenden Tenants
- **Sichere Anmeldung:** Multi-Faktor-Authentifizierung (MFA) und Conditional Access
- **Synchronisation:** Entra Connect mit eigenen Regeln, Filtern und Writeback
- **Single Sign-on:** Anbindung von Anwendungen über SAML, OAuth und OpenID Connect, mit ADFS oder Entra ID
- **Privilegierte Zugriffe:** zeitlich begrenzte Administratorrechte mit Freigabe und Protokoll
- **Active Directory:** Design, Zusammenführung von Forests, Domänencontroller und Wiederherstellung
- **Automatisierung:** Eintritt, Wechsel und Austritt aus dem Personalsystem bis ins Active Directory

**03 Warum beides zusammen**
Die meisten Unternehmen betreiben Active Directory und Entra ID parallel. Fehler entstehen oft dazwischen: bei der Synchronisation, bei Anmeldeverfahren und bei Anwendungen, die nur eine der beiden Welten kennen. Wir kennen beide Seiten und entwickeln fehlende Verbindungsstücke selbst.

**04 Beispiel aus der Praxis** `[F2]`
Für eine Organisation im Gesundheitswesen haben wir einen Entra-ID-Tenant von Grund auf entworfen und aufgebaut: mit Conditional Access, MFA, geregelten Administratorrechten und der Anbindung des bestehenden Active Directory über Entra Connect.

**05 Häufige Fragen**
- **Ersetzt Entra ID unser Active Directory?** Nicht automatisch. Solange Server und Fachanwendungen Active Directory brauchen, laufen beide parallel.
- **Brauchen wir ADFS noch?** Das hängt von Ihren Anwendungen ab. Viele lassen sich direkt an Entra ID anbinden. Welche nicht, zeigt die Bestandsaufnahme.
- **Was kostet das?** Einen ersten Richtwert gibt der [Preis-Kalkulator](/#preise), eine Aufwandschätzung erhalten Sie nach der Bestandsaufnahme.

**Abschluss**
Wo stehen Sie mit Entra ID? Beschreiben Sie uns kurz Ihre Umgebung und Ihr Ziel. [Kontakt aufnehmen](/#kontakt) · [So gehen wir vor](/#vorgehen) · [Exchange-Migration und Hybrid](/exchange-migration)

### 7.3 Links auf der Startseite

Je ein Link unter dem Kartentext, neben dem bestehenden „( Details )“:
- Collaboration-Management → `/exchange-migration`, Text „( Exchange-Migration )“
- Identity-Management → `/entra-id`, Text „( Entra ID )“

### 7.4 Belege

| Aussage | Quelle |
|---|---|
| Support-Ende 14.10.2025 | [Microsoft Learn, Supportability Matrix](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/supportability-matrix), geprüft 07.12.2026 |
| ESU-Ende Oktober 2026 | [Exchange Team Blog, ESU-Erinnerung](https://techcommunity.microsoft.com/blog/exchange/reminder-exchange-2016-and-2019-esu-program-ends-in-october-2026/4539033), nur über die Suche geprüft |
| „permanently vulnerable“, keine Updates | [Exchange Team Blog, 10.11.2026](https://techcommunity.microsoft.com/blog/exchange/released-november-2026-exchange-server-security-updates/4570368), geprüft 07.12.2026 |
| EWS-Abschaltung April 2027, Ausfall von „rich coexistence“ | [Exchange Team Blog, 07.05.2026](https://techcommunity.microsoft.com/blog/exchange/released-may-2026-exchange-server-hotfix-update/4517516), geprüft 07.12.2026 |
| Fachbegriffe und Beispiele | `src/skills.json`; LinkedIn-Profil der Projektleitung (Export Oktober 2026) |
| „Wir verkaufen keine Lizenzen“, „unabhängig“ | `[Auftrag]`, bestätigt 08.12.2026 |

Der Abschnitt „Warum jetzt“ veraltet im April 2027 und ist dann anzupassen.

## 8. Auswirkungen ausserhalb des Codes

- [ ] Datenschutzerklärung nachführen: nicht nötig (kein neuer Dienst)
- [x] `sitemap.xml`: `lastmod` nachgeführt (BP-018), zwei neue Adressen (BP-019)
- [x] JSON-LD und Meta-Texte angepasst (BP-019)
- [ ] Search Console (Projektleitung): nach BP-019 Indexierung der zwei neuen Seiten beantragen
- [ ] Kalkulator-Referenzfall: unverändert (DEC-008)

## 9. Validierung

| Kriterium | Ergebnis | Nachweis |
|---|---|---|
| BP-018: Weiterleitung, Sitemap, AGB-Titel | erfüllt | `npm test` 11 bestanden, 3 übersprungen (Secrets, pages.dev); `npm run test:browser` 5 von 5 (07.12.2026, lokal) |
| BP-018 live | erfüllt | 08.12.2026: 301 und AGB-Titel live; `npm test` live 12 bestanden, 1 übersprungen, 1 fehlgeschlagen („Interne Links“: Cloudflare ersetzt E-Mail-Adressen durch `/cdn-cgi/l/email-protection`, das 404 liefert; nicht durch CHG-004 verursacht) |
| BP-019 | erfüllt (lokal) | `npm test` 12 bestanden, 3 übersprungen; `npm run test:browser` 5 von 5; Überlauf 0 px bei 1440/800/390; Lighthouse SEO 100 auf allen sechs Seiten, Performance der Leistungsseiten 99 |
| BP-019: Links auf `/#kontakt`, `/#preise`, `/#vorgehen` | erfüllt | Ziel stimmt (1440/390 px); seit BP-020 ohne vorheriges Intro (DEC-028) |

## 10. Abschluss

- Freigabe durch: Projektleitung · 08.12.2026
- Commit/Deployment: BP-018 `68b2448` · BP-019 und BP-020 im Folgecommit
- SDD nachgeführt: `decisions.md`, `build_plan.md`, `project_plan.md` (OP-010, OP-016, REQ-055), `SEO-IMPLEMENTATION.md`, `Todo.md` (AI-Karte rückt auf CHG-005)
