<p><img src="https://github.com/Incident-Details/.github/raw/main/assets/incident-details-logo-light.png#gh-light-mode-only" alt="Incident Details" width="400"><img src="https://github.com/Incident-Details/.github/raw/main/assets/incident-details-logo-dark.png#gh-dark-mode-only" alt="Incident Details" width="400"></p>

**One record per cyber incident: a permanent name, a severity score anyone can recompute, and the sources behind
every fact.** Free to read at [incidentdetails.com](https://www.incidentdetails.com).

A vulnerability has one name everywhere: its CVE ID. An incident has a different name in every article, tracker
and report, no agreed measure of how bad it was, and no shared words for how it began. Incident Details gives each
incident a permanent ID, one record, and a score with a vector string, so incidents can be counted, compared and
cited.

## What is on the site

- **Incidents:** breaches, ransomware, outages and espionage, each with its dates, victim, attacker, cause, figures and
  sources. A claim by an attacker is shown as a claim and never treated as a fact.
- **Actors and organisations:** permanent `ACT` and `ORG` identifiers, with every incident linked to them.
- **Supply-chain links:** which incidents came from a breached supplier, and who else that supplier serves.
- **Open data:** a JSON API, STIX 2.1 over TAXII 2.1, MISP, CSV, and an RSS feed. Records are CC BY 4.0.

## Open data

Every record is also a file: [incident-details-data](https://github.com/Incident-Details/incident-details-data) holds
each incident as IRF JSON with a CSV index, rewritten at each publication, so its history is the history of the
records. CC BY 4.0.

## Open standards

| Standard | Defines | Like |
|---|---|---|
| **INC ID** | A permanent identifier for each incident, such as `INC-2026-00042` | CVE ID |
| **ISS** | Incident Severity Score: who was harmed, how many, how badly, from 0 to 10 | CVSS |
| **ICE** | Incident Cause Enumeration: how incidents start | CWE |
| **IRF** | Incident Record Format: the JSON shape of a record | CVE JSON |

The specifications are public domain (CC0) in
[incident-details-standards](https://github.com/Incident-Details/incident-details-standards). Anyone may implement
them, with or without Incident Details.

Score an incident of your own:

```
https://www.incidentdetails.com/api/v1/score?vector=ISS:1.0/PB:M/PS:2/OB:L/OS:3/SB:H/SS:3/H:P-PRI2+O-FUN3+S-FUN3/AS:C
```

## Get involved

- A fact is wrong or missing: open an issue on [incident-details-data](https://github.com/Incident-Details/incident-details-data/issues) with the record's INC ID and a source.
- The standards fall short on a real incident: open an issue describing the incident, the result the standard gives
  and the result you expect.
