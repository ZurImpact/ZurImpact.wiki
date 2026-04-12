<html>
<body>
<h2>Tech Stack</h2>
<ul>
<li><strong>Java 21</strong> mit <strong>Spring Framework</strong></li>
<li><strong>PostgreSQL 16</strong> als primäre Datenbank</li>
<li><strong>Redis</strong> (optional, für Caching)</li>
<li><strong>Firebase Admin SDK</strong> für Token-Validierung</li>
</ul>
<h2>Ordnerstruktur</h2>
<pre><code>
backend/
├── src/main/java/
│   └── com/zhaw/backend/
│       ├── config/          # Konfiguration (z. B. Persistence/Security)
│       ├── controller/      # REST Controller (Endpoints)
│       ├── enums/           # Domänen-Enums
│       ├── mappers/         # Mapping (z. B. Entity ↔ DTO)
│       ├── model/           # Entities/Domain-Modelle
│       ├── security/        # Auth/Security-Setup
│       ├── service/         # Business-Logik
│       └── validator/       # Validierung
├── src/main/resources/
│   ├── db/migration/        # Flyway Migrations
│   ├── db.dummydata/        # Seed/Dummy-Data
│   └── swagger-test-payloads.md
├── src/test/java/
│   ├── ch/zhaw/zurimpact/   # Tests (config/dao/service)
│   └── com/zhaw/backend/    # Tests (controller/mappers/service/validator)
└── pom.xml
</code></pre>
<h2>API-Struktur</h2>
<p>Alle Endpoints sind unter <code>/api/v1/</code> erreichbar.</p>

Methode | Pfad | Beschreibung
-- | -- | --
GET | /api/actions | List actions with optional filters (text, points, tags, validUntil).
GET | /api/actions/{id} | Get a single action by ID (includes subtasks).
POST | /api/actions | Create a new action (optionally with subtasks).
PUT | /api/actions/{id} | Update an existing action by ID.
DELETE | /api/actions/{id} | Delete an action by ID.
POST | /api/actions/startAction | Mark an action as started for a user.
POST | /api/actions/completeAction |Mark an action as completed for a user.
POST | /api/actions/cancelAction | Cancel an in‑progress action for a user.
POST | /api/auth/login | Authenticate user and issue a session cookie.
POST | /api/auth/logout | Invalidate session and clear auth cookie.
GET | /api/settings | Return settings info for the authenticated user.
PATCH | /api/settings/username | Request a username change for the authenticated user.
POST | /api/subTasks/completeSubTask | Complete a subtask for a user.
PUT | /api/subTasks/{id} | Update an existing subtask by ID.
DELETE | /api/subTasks/{id} | Delete a subtask by ID.
GET | /api/userActionHistory/getUserActions | Get a user’s action history (optionally filter by active).
GET| /api/vouchers | List all vouchers.

<h2>Lokaler Start</h2>
<pre><code class="language-bash">
DB
------
rename .env.example to .env
fill in password for DB
build and run docker container
------
Backend
------
Configure Tomcat:
use war exploded
VM options same as in .env file
mvn clean install
start tomcat
</code></pre>
<p>Oder via Root-Makefile:</p>
<pre><code class="language-bash">make backend
</code></pre>
<p>API erreichbar unter <code>http://localhost:8080/backend_war_exploded/swagger-ui/index.html</code></p></body></html><!--EndFragment-->
<section>
  <h2>User Management: Early Phase Strategy</h2>
  <p>
    In this development phase, we have transitioned from in-memory user maps to a 
    <strong>Database-Driven Authentication</strong> system. To facilitate testing without 
    a registration UI, we use "Seeded Users" managed via Flyway migrations.
  </p>

  <div style="background-color: #f6f8fa; border: 1px solid #d0d7de; border-radius: 6px; padding: 16px; margin-bottom: 20px;">
    <h3>Key Credentials</h3>
    <table style="width: 100%; border-collapse: collapse;">
      <thead>
        <tr style="background-color: #ffffff; border-bottom: 2px solid #d0d7de;">
          <th style="text-align: left; padding: 8px;">Role</th>
          <th style="text-align: left; padding: 8px;">Permissions</th>
        </tr>
      </thead>
      <tbody>
        <tr style="border-bottom: 1px solid #d0d7de;">
          <td style="padding: 8px;"><strong>Admin</strong></td>
          <td>ROLE_USER, ROLE_ADMIN</td>
        </tr>
        <tr style="border-bottom: 1px solid #d0d7de;">
          <td style="padding: 8px;"><strong>User</strong></td>
          <td>ROLE_USER</td>
        </tr>
        <tr style="border-bottom: 1px solid #d0d7de;">
          <td style="padding: 8px;"><strong>Partner</strong></td>
          <td>ROLE_PARTNER</td>
        </tr>
      </tbody>
    </table>
  </div>

  <h3>Technical Implementation</h3>
  <ul>
    <li>
      <strong>Database Seeding:</strong> Users are injected via <code>V8__add_roles_to_users.sql</code>. 
      Roles are stored as comma-separated strings (e.g., <code>"ROLE_USER,ROLE_ADMIN"</code>).
    </li>
    <li>
      <strong>DAO Layer:</strong> The <code>UserDao</code> uses a custom <code>RowMapper</code> to 
      split the database string into a Java <code>Set&lt;Role&gt;</code> for the application logic.
    </li>
    <li>
      <strong>Security:</strong> The <code>AuthService</code> performs real BCrypt password 
      matching against the database records.
    </li>
    <li>
      <strong>DTO Strategy:</strong> All API responses use <code>UserDto</code> via <code>UserMapper</code> 
      to ensure the <code>passwordHash</code> is never leaked to the frontend.
    </li>
  </ul>

  <hr />

  <h3>Data Flow</h3>
  <pre style="background-color: #f6f8fa; padding: 10px; border-radius: 5px; overflow-x: auto;">
# Data Flow Through the Application
This section describes how data typically flows through the backend.
1) **Client → API**
- A client (web or mobile) sends an HTTP request to a REST endpoint in the controller layer.
2) **Controller → Service**
- The controller validates inputs (or triggers validation) and delegates the request to the service layer.
3) **Service → Domain & Persistence**
- The service applies business rules, orchestrates operations, and calls the persistence layer as needed.
- Entities are created/updated based on the domain model.
4) **Persistence → Database**
- Repositories (or DAO equivalents) read/write data in the database.
5) **Database → Service → Controller**
- Retrieved entities are returned to the service, optionally mapped into DTOs.
- The controller prepares the HTTP response.
6) **Controller → Client**
- The response is serialized to JSON and returned to the client.
## Cross‑Cutting Concerns
- **Security**: Authentication/authorization checks may occur before or within controller/service execution.
- **Validation**: Input and domain validation ensure data integrity.
- **Mappers**: Convert between entities and API models where necessary.
- **Migrations**: Schema changes are handled by migration scripts at startup/deployment.
  </pre>
</section>
</body>
</html>