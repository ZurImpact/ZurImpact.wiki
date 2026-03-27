<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Backend</h1>
<h2>Tech Stack</h2>
<ul>
<li><strong>Java 24</strong> mit <strong>Spring Boot</strong></li>
<li><strong>PostgreSQL 18</strong> als primäre Datenbank</li>
<li><strong>Redis</strong> (optional, für Caching)</li>
<li><strong>Firebase Admin SDK</strong> für Token-Validierung</li>
</ul>
<h2>Ordnerstruktur</h2>
<pre><code>backend/
├── src/main/java/
│   └── ch/zurimpact/
│       ├── config/          # Spring Config, Security, Firebase Setup
│       ├── controller/      # REST Controller (Endpoints)
│       ├── service/         # Business-Logik
│       ├── repository/      # JPA Repositories (Datenbankzugriff)
│       ├── model/           # Entities (DB-Tabellen)
│       ├── dto/             # Data Transfer Objects (Request/Response)
│       └── exception/       # Custom Exceptions &amp; Error Handling
├── src/main/resources/
│   ├── application.yml      # Konfiguration (DB, Firebase, etc.)
│   └── db/migration/        # Flyway/Liquibase Migrations
└── pom.xml
</code></pre>
<h2>API-Struktur</h2>
<p>Alle Endpoints sind unter <code>/api/v1/</code> erreichbar.</p>

Methode | Pfad | Beschreibung
-- | -- | --
GET | /api/v1/actions | Alle verfügbaren Actions
GET | /api/v1/actions/{id} | Action Detail
POST | /api/v1/actions/{id}/checkin | GPS Check-in ausführen
GET | /api/v1/users/me | Eigenes Profil & Credits
GET | /api/v1/partners | Partnerliste
[weitere ergänzen] |   |  


<h2>Lokaler Start</h2>
<pre><code class="language-bash">cd backend
./mvnw spring-boot:run
</code></pre>
<p>Oder via Root-Makefile:</p>
<pre><code class="language-bash">make backend
</code></pre>
<p>API erreichbar unter <code>http://localhost:8080</code></p></body></html><!--EndFragment-->
</body>
</html>