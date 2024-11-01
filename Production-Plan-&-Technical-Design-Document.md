# Production Plan & Technical Design Document
## 1. Production Plan
### 1.1. Project Overview
Projectnaam: W.I.P.<br>
Teamleden: Violet Catsburg (Programmeur), Bert Mulder (Docent), Bieke Wijnmaalen (Docent), Jannes van Beek (Docent), Mike Boutkan (Docent).<br>
Projectdoel: Het doel van dit spel is om wiskunde te combineren met sport voor kinderen door wiskunde te gebruiken tijdens sportlessen.<br>
Tijdlijn: 11-11-2024 / 26-01-2025 <br>

### 1.2. Milestones en Deadlines

**Week 1**<br>
Pre-production voltooid - GDD compleet, technische vereisten gedefinieerd, projectstructuur opgezet.<br>
**Week 2-4**<br>
Eerste prototype concept - Kernmechaniek geïmplementeerd, simpel UI aanwezig.<br>
**Week 5-6**<br>
Tweede prototype - Gameplay-elementen verfijnd, gehost voor gebruik.<br>
**Week 7-8**<br>
Playtesting en iteratie - Playtesting, bugfixing, iteraties op basis van feedback.<br>
**Week 9**<br>
Finale prototype presentatie - Functioneel prototype, presentatie voorbereid, klaar voor demonstratie.<br>

### 1.3. Taakverdeling

Programmeur(s): Verantwoordelijk voor het schrijven van code, game mechanics en Unity scripting.<br>
Artist(s): Verantwoordelijk voor het maken van 2D/3D assets, textures en animaties.<br>
Project Manager: Coördinatie van het team, bewaakt deadlines en zorgt voor goede communicatie.<br>

### 1.4. Risicomanagement

Technische risico's: Live scores voor alle gebruikers aanpassen met alleen toegang tot lokale gedeeltes<br>
Planning risico's: Mogelijk niet vaak te testen op echte gebruikers (kinderen). Alleen intern.<br>
Oplossingen: Prioriteringen stellen en goed duidelijk maken. Ook gebruik maken van een goed testplan.<br>

### 1.5. Budget

Tijd: ~40 tot 45 uur per week per teamlid<br>

### 1.6. Communicatie en Samenwerking

Meetingschema: Eens per week met Lex, eens per week met ontwikkelteam<br>
Communicatiemiddelen: GitHub en Microsoft 365 (Teams, Outlook)<br>

## 2. Technical Design Document (TDD)
### 2.1. Inleiding

Doel van het document: Beschrijving van de technische specificaties en vereisten voor het spel.<br>
Link naar Game Design Document: W.I.P.<br>

### 2.2. Systeemarchitectuur

Software: Unity 6000.0.x, Visual Studio Code 1.94.x<br>
Platformen: Android en iOS (Tablets en mobiel).<br>
Technologie Stacks: C#<br>
Hardware: Laptop/PC voor development. Tablet, Android mobiele telefoon, iOS mobiele telefoon voor testing.<br>
Minimum systeemvereisten: Internetverbinding vereist. Moet een Unity web app kunnen runnen.<br>

### 2.3. Gameplay Mechanics

Core Mechanics: Mix van quiz stijl wiskunde vragen en een digitaal scoreboard voor groepsleiders om bij te houden.<br>
Physics: Unity physics engine kan gebruikt worden voor eventuele wiskundige mini-games of indien mogelijk binnen de UI elementen.<br>
User Interface (UI): W.I.P.<br>
Input System: Touch interface is standaard in combinatie van een (on-screen) toetsenbord. Maar gebruik van een muis en toetsenbord zou ook mogelijk moeten zijn voor testing.<br>

### 2.4. Code Architectuur

Projectstructuur: Volgens Unity standaard: [Best practices for organizing your Unity project | Unity](https://unity.com/how-to/organizing-your-project)<br>
Class Diagram:<br>
![classdiagram](https://github.com/user-attachments/assets/79060867-8a79-449c-afa1-2126f3ee0833)<br>
Design Patterns: W.I.P. Minimaal een Game Manager Singleton.<br>
Scripting Guidelines: Volgens Unity standaard:<br>
[Naming and code style tips for C# scripting in Unity](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity)<br>
[Formatting best practices for C# scripting in Unity](https://unity.com/how-to/formatting-best-practices-c-scripting-unity)<br>

### 2.5. AI en NPC Systemen

AI-Systemen: Op het moment zijn hier geen plannen voor.<br>

### 2.6. Audio en Animatie

Audio Systemen: Unity's AudioSource componenten, SoundManager scripts<br>
Animatie Pipelines: Unity's Animator<br>

### 2.7. Versiebeheer en Backups

Version Control: GitHub via GitHub classroom.<br>
Werkwijze: Feature en bugfix branches met pull requests<br>

Clone de repository en maak een nieuwe branch<br>
Werk in Unity, gebruik prefabs en multi-scene editing<br>
Commit en push regelmatig kleine wijzigingen<br>
Maak een pull request aan en laat het reviewen<br>
Rebase of merge main naar je branch indien nodig<br>
Los feedback op en merge de naar main<br>
Verwijder oude branches en houd je repository up-to-date<br>
Backup Procedures: Hoe en hoe vaak er backups worden gemaakt van belangrijke bestanden.<br>

### 2.8. Testplan

Playtesting Plan: Playtests worden gedaan met een klas kinderen en begeleiders. Het plan is om deze tests te doen bij de betrokken school die dit poject aangevraagd heeft. 13-01-2025 is er een testdag vanuit de HU.<br>
Unit Tests: W.I.P. Zou goed zijn om naar te kijken.