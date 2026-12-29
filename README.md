# Backend Portfolio

Übersicht meiner Backend-Projekte im Rahmen des Backend-Zertifikats der Developer Akademie.
Alle Projekte sind mit Django und Django REST Framework (DRF) umgesetzt.

## Projekte

| Projekt | Beschreibung | Features | Repository |
|---------|--------------|----------|------------|
| **KanMind** | REST-API für ein Kanban-Board (Boards, Tasks, Kommentare) | Token-Authentifizierung, Registrierung/Login, Rechteverwaltung | [project.KanMind-backend](https://github.com/rmmejder-DA/project.KanMind-backend) |
| **Coderr** | Backend eines Marktplatzes für Dienstleistungen (Angebote, Bestellungen, Bewertungen) | Rollen Kunde/Anbieter, Berechtigungen, Filter und Suche | [project.Coderr_backend](https://github.com/rmmejder-DA/project.Coderr_backend) · [Deployment](https://github.com/rmmejder-DA/project.Coderr_backend) |
| **Quizly** | Erzeugt aus einem YouTube-Video ein 10-Fragen-Quiz | Audio-Download mit yt-dlp, Transkription mit OpenAI Whisper, Fragengenerierung mit Google Gemini, JWT-Auth in HTTP-only-Cookies | [Quizly_backend](https://github.com/rmmejder-DA/Quizly_backend) |

## Eingesetzte Technologien

- Python, Django, Django REST Framework
- Authentifizierung (Token bzw. JWT)
- Git / GitHub
- Tests und Linting (`manage.py test`, coverage, flake8)

## Hinweise

- Geheime Schlüssel und `.env`-Dateien sind nicht im Repository enthalten.
- Setup-Anleitungen findet man im README des jeweiligen Projekts.
