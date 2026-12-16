# CheatSheet PostgreSQL 18
 
Referència ràpida per a l'administració d'usuaris, rols, bases de dades i permisos. Exemples pensats per a Ubuntu/Debian (paquet `postgresql-18`). Les dades d'exemple (xarxa, usuaris, BBDD, contrasenyes) s'han d'adaptar a cada cas.
 
---
 
## 0. Accés i meta-ordres de psql
 
```bash
sudo -u postgres psql                    # entrar com a superusuari local
psql -h 192.168.1.10 -U anna -d botiga   # connexió remota
```
 
| Ordre | Funció | Ordre | Funció |
|---|---|---|---|
| `\l` | Llistar bases de dades | `\du` | Llistar rols/usuaris |
| `\c botiga` | Canviar de BBDD | `\drg` | Pertinença a rols (amb opcions) |
| `\dn` | Llistar esquemes | `\dp` | Permisos de taules |
| `\dt vendes.*` | Taules d'un esquema | `\ddp` | Permisos per defecte |
| `\d taula` | Estructura d'una taula | `\conninfo` | Dades de la connexió actual |
| `\password anna` | Canviar contrasenya (segur) | `\q` | Sortir |
 
---
 
## 1. Configurar la connexió des de la LAN
 
**Fitxers** (Debian/Ubuntu):
- `/etc/postgresql/18/main/postgresql.conf`
- `/etc/postgresql/18/main/pg_hba.conf`
 
Per localitzar-los des de psql:
 
```sql
SHOW config_file;
SHOW hba_file;
```
 
**Pas 1 — `postgresql.conf`**: escoltar a la xarxa.
 
```ini
listen_addresses = '*'          # o '192.168.1.10' (IP concreta del servidor)
port = 5432
password_encryption = scram-sha-256
```
 
**Pas 2 — `pg_hba.conf`**: permetre la subxarxa (format: `TIPUS  BBDD  USUARI  ADREÇA  MÈTODE`).
 
```
# Tota la LAN, totes les BBDD i usuaris
host    all      all         192.168.1.0/24   scram-sha-256
# Més restrictiu: només una BBDD i un rol de grup (+ = membres del rol)
host    botiga   +app_users  192.168.1.0/24   scram-sha-256
```
 
**Pas 3 — Aplicar canvis i obrir el tallafoc**
 
```bash
sudo systemctl restart postgresql      # necessari si canvies listen_addresses
sudo ufw allow from 192.168.1.0/24 to any port 5432 proto tcp
ss -tlnp | grep 5432                   # comprovar que escolta a 0.0.0.0
```
 
```sql
SELECT pg_reload_conf();               -- n'hi ha prou per a canvis a pg_hba.conf
```
 
> **Novetat PG18:** l'autenticació `md5` queda obsoleta (*deprecated*) i s'eliminarà en una versió futura; `CREATE/ALTER ROLE` mostren un avís si es desa una contrasenya MD5. Cal fer servir `scram-sha-256`.
>
> Les regles de `pg_hba.conf` s'avaluen de dalt a baix: s'aplica la primera que coincideix.
 
---
 
## 2. Crear usuari amb login
 
```sql
CREATE ROLE anna WITH LOGIN PASSWORD 'CONTRASENYA';
-- Equivalent (CREATE USER implica LOGIN):
CREATE USER anna PASSWORD 'CONTRASENYA';
 
-- Amb opcions habituals
CREATE ROLE pere WITH LOGIN PASSWORD 'CONTRASENYA'
  CREATEDB                       -- pot crear BBDD
  CONNECTION LIMIT 5             -- màxim de connexions simultànies
  VALID UNTIL '2027-06-30';      -- caducitat de la contrasenya
```
 
```bash
# Des del shell
sudo -u postgres createuser --login --pwprompt anna
```
 
**Atributs:** `LOGIN` / `NOLOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `REPLICATION`, `BYPASSRLS`, `INHERIT` / `NOINHERIT`.
 
---
 
## 3. Canviar contrasenya
 
```sql
ALTER ROLE anna WITH PASSWORD 'NOVA_CONTRASENYA';
\password anna                            -- recomanat: no queda a l'historial ni als logs
ALTER ROLE anna VALID UNTIL 'infinity';   -- treure caducitat
ALTER ROLE anna WITH PASSWORD NULL;       -- eliminar contrasenya (no podrà entrar per scram)
```
 
---
 
## 4. Eliminar usuari
 
Un rol no es pot eliminar si és propietari d'objectes o té permisos assignats. Cal executar els dos primers passos **a cada BBDD** on tingui objectes:
 
```sql
REASSIGN OWNED BY anna TO postgres;   -- traspassa la propietat dels objectes
DROP OWNED BY anna;                   -- elimina els permisos restants
DROP ROLE IF EXISTS anna;
```
 
```bash
sudo -u postgres dropuser anna        # des del shell
```
 
---
 
## 5. Crear base de dades
 
```sql
CREATE DATABASE botiga
  OWNER anna
  ENCODING 'UTF8'
  TEMPLATE template0;
 
ALTER DATABASE botiga OWNER TO pere;          -- canviar propietari
ALTER DATABASE botiga RENAME TO botiga_old;   -- reanomenar
DROP DATABASE IF EXISTS botiga WITH (FORCE);  -- elimina tancant connexions actives
```
 
```bash
sudo -u postgres createdb -O anna botiga      # des del shell
```
 
Bona pràctica: impedir que tothom s'hi connecti per defecte.
 
```sql
REVOKE CONNECT ON DATABASE botiga FROM PUBLIC;
```
 
---
 
## 6. Crear esquemes (schemas)
 
```sql
\c botiga
CREATE SCHEMA vendes;
CREATE SCHEMA IF NOT EXISTS rrhh AUTHORIZATION anna;   -- anna en serà propietària
 
ALTER SCHEMA vendes OWNER TO anna;
ALTER SCHEMA vendes RENAME TO comercial;
DROP SCHEMA rrhh;               -- només si és buit
DROP SCHEMA rrhh CASCADE;       -- elimina també tot el contingut
```
 
**`search_path`** (ordre de cerca d'esquemes):
 
```sql
SHOW search_path;
SET search_path TO vendes, public;                                    -- només la sessió
ALTER ROLE anna IN DATABASE botiga SET search_path = vendes, public;  -- permanent
```
 
> Des de PG15, el rol `PUBLIC` **no** té permís `CREATE` a l'esquema `public`: cal concedir-lo explícitament si es necessita.
 
---
 
## 7. Crear taules
 
```sql
CREATE TABLE vendes.clients (
  id        integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nom       varchar(100) NOT NULL,
  email     varchar(150) UNIQUE,
  alta      date DEFAULT CURRENT_DATE
);
 
CREATE TABLE vendes.comandes (
  id        uuid DEFAULT uuidv7() PRIMARY KEY,          -- uuidv7(): nou a PG18
  client_id integer NOT NULL REFERENCES vendes.clients(id) ON DELETE CASCADE,
  quantitat integer CHECK (quantitat > 0),
  preu      numeric(10,2) NOT NULL,
  total     numeric(12,2) GENERATED ALWAYS AS (quantitat * preu)  -- virtual per defecte a PG18
);
```
 
```sql
ALTER TABLE vendes.clients ADD COLUMN telefon varchar(15);
ALTER TABLE vendes.clients ALTER COLUMN nom TYPE varchar(150);
ALTER TABLE vendes.clients RENAME COLUMN telefon TO mobil;
ALTER TABLE vendes.clients DROP COLUMN mobil;
ALTER TABLE vendes.clients OWNER TO anna;
DROP TABLE IF EXISTS vendes.comandes;
```
 
---
 
## 8. Crear rols (de grup)
 
Un rol de grup és un rol **`NOLOGIN`** que agrupa permisos. Els usuaris n'hereten els permisos en ser-ne membres.
 
```sql
CREATE ROLE lectors   NOLOGIN;
CREATE ROLE editors   NOLOGIN;
CREATE ROLE app_users NOLOGIN;
 
ALTER ROLE editors RENAME TO escriptors;
DROP ROLE lectors;      -- (mateixes condicions que en eliminar usuari)
```
 
**Rols predefinits útils:** `pg_read_all_data`, `pg_write_all_data`, `pg_maintain` (VACUUM/ANALYZE/REINDEX), `pg_monitor`, `pg_read_all_settings`, `pg_signal_backend`.
 
---
 
## 9. Assignar rols
 
```sql
GRANT lectors TO anna;
GRANT lectors, editors TO pere;
GRANT editors TO anna WITH ADMIN OPTION;            -- anna podrà afegir/treure membres
-- Opcions de pertinença (PG16+):
GRANT editors TO pere WITH INHERIT FALSE, SET TRUE; -- no hereta; ha de fer SET ROLE
GRANT pg_read_all_data TO auditor;                  -- rol predefinit
```
 
```sql
SET ROLE editors;      -- actuar temporalment com a editors
RESET ROLE;            -- tornar al rol original
\drg                   -- veure pertinences i opcions
```
 
---
 
## 10. Treure rols
 
```sql
REVOKE lectors FROM anna;
REVOKE ADMIN OPTION FOR editors FROM anna;   -- treu només l'opció d'administrar
REVOKE editors FROM pere CASCADE;            -- també el que pere hagi concedit amb aquest rol
```
 
---
 
## 11. Assignar permisos
 
**Cadena d'accés:** per llegir una taula cal tenir permís a cada nivell:
**BBDD (`CONNECT`) → esquema (`USAGE`) → taula (`SELECT`…)**
 
| Objecte | Privilegis |
|---|---|
| DATABASE | `CONNECT`, `CREATE`, `TEMPORARY` |
| SCHEMA | `USAGE`, `CREATE` |
| TABLE | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER`, `MAINTAIN` |
| SEQUENCE | `USAGE`, `SELECT`, `UPDATE` |
| FUNCTION | `EXECUTE` |
 
```sql
-- Nivell base de dades i esquema
GRANT CONNECT ON DATABASE botiga TO lectors, editors;
GRANT USAGE ON SCHEMA vendes TO lectors, editors;
GRANT CREATE ON SCHEMA vendes TO editors;
 
-- Nivell taula
GRANT SELECT ON vendes.clients TO lectors;
GRANT SELECT, INSERT, UPDATE, DELETE ON vendes.clients TO editors;
GRANT SELECT ON ALL TABLES IN SCHEMA vendes TO lectors;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA vendes TO editors;
GRANT ALL PRIVILEGES ON vendes.comandes TO anna;
 
-- Nivell columna
GRANT SELECT (id, nom) ON vendes.clients TO becari;
GRANT UPDATE (email) ON vendes.clients TO editors;
 
-- Permetre que el receptor els torni a concedir
GRANT SELECT ON vendes.clients TO anna WITH GRANT OPTION;
```
 
**Permisos per defecte** (s'apliquen a les taules que es creïn **en el futur**; `ALL TABLES` només afecta les existents):
 
```sql
ALTER DEFAULT PRIVILEGES FOR ROLE anna IN SCHEMA vendes
  GRANT SELECT ON TABLES TO lectors;
ALTER DEFAULT PRIVILEGES FOR ROLE anna IN SCHEMA vendes
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO editors;
```
 
**Treure permisos:**
 
```sql
REVOKE INSERT, DELETE ON vendes.clients FROM editors;
REVOKE ALL ON ALL TABLES IN SCHEMA vendes FROM lectors;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```
 
**Comprovar permisos:**
 
```sql
\dp vendes.*
\ddp
SELECT has_table_privilege('anna', 'vendes.clients', 'SELECT');
SELECT has_schema_privilege('anna', 'vendes', 'USAGE');
```
 
---
 
## 12. Consultar usuaris, rols, permisos i objectes
 
### Meta-ordres ràpides de psql
 
| Ordre | Mostra |
|---|---|
| `\du` / `\du+` | Usuaris i rols amb els seus atributs (`+` = amb descripció) |
| `\du anna` | Un rol concret |
| `\drg` | Qui és membre de quin rol, amb les opcions ADMIN / INHERIT / SET (PG16+) |
| `\l+` | BBDD amb propietari, codificació, mida i permisos d'accés |
| `\dn+` | Esquemes amb propietari i permisos |
| `\dt+ vendes.*` | Taules d'un esquema amb propietari i mida |
| `\dp vendes.*` (o `\z`) | Permisos de taules, vistes i seqüències (i de columnes) |
| `\ddp` | Permisos per defecte (`ALTER DEFAULT PRIVILEGES`) |
| `\conninfo` | Usuari, BBDD, servidor i port de la connexió actual |
 
> **Com llegir els permisos (ACL)** que mostren `\l`, `\dn` i `\dp`: `anna=arwd/postgres` vol dir que *postgres* ha donat a *anna* els permisos `a` INSERT, `r` SELECT, `w` UPDATE i `d` DELETE. Altres lletres: `D` TRUNCATE, `x` REFERENCES, `t` TRIGGER, `m` MAINTAIN, `X` EXECUTE, `U` USAGE, `C` CREATE, `c` CONNECT, `T` TEMPORARY. Un `*` darrere d'una lletra indica `WITH GRANT OPTION`. Si no hi ha nom abans del `=`, el permís és per a `PUBLIC`.
 
### Qui soc i on estic
 
```sql
SELECT current_user, session_user, current_database(), current_schema();
SHOW search_path;
```
 
### Usuaris i rols
 
```sql
-- Tots els rols amb els atributs principals
SELECT rolname, rolcanlogin AS login, rolsuper AS superusuari,
       rolcreatedb AS crea_bd, rolcreaterole AS crea_rols,
       rolconnlimit AS limit_conn, rolvaliduntil AS caducitat
FROM pg_roles
WHERE rolname !~ '^pg_'           -- amaga els rols predefinits del sistema
ORDER BY rolname;
 
-- Només els usuaris (rols amb LOGIN)
SELECT rolname FROM pg_roles WHERE rolcanlogin ORDER BY rolname;
 
-- Només els rols de grup (sense LOGIN)
SELECT rolname FROM pg_roles WHERE NOT rolcanlogin AND rolname !~ '^pg_';
 
-- Configuració específica d'un rol (p. ex. search_path)
SELECT r.rolname, d.datname, s.setconfig
FROM pg_db_role_setting s
JOIN pg_roles r ON r.oid = s.setrole
LEFT JOIN pg_database d ON d.oid = s.setdatabase;
```
 
### Pertinença a rols (qui és membre de què)
 
```sql
SELECT m.rolname  AS membre,
       r.rolname  AS rol,
       g.rolname  AS concedit_per,
       am.admin_option, am.inherit_option, am.set_option
FROM pg_auth_members am
JOIN pg_roles r ON r.oid = am.roleid
JOIN pg_roles m ON m.oid = am.member
JOIN pg_roles g ON g.oid = am.grantor
ORDER BY membre, rol;
 
-- Tots els rols que té un usuari, també els heretats indirectament
SELECT rolname FROM pg_roles WHERE pg_has_role('anna', oid, 'MEMBER');
```
 
### Permisos sobre bases de dades i esquemes
 
```sql
-- BBDD: propietari i ACL
SELECT datname, pg_get_userbyid(datdba) AS propietari, datacl
FROM pg_database ORDER BY datname;
 
-- Esquemes: propietari i ACL
SELECT nspname AS esquema, pg_get_userbyid(nspowner) AS propietari, nspacl
FROM pg_namespace
WHERE nspname NOT LIKE 'pg_%' AND nspname <> 'information_schema';
```
 
### Permisos sobre taules i columnes
 
```sql
-- Permisos de taula d'un usuari o rol
SELECT grantee, table_schema, table_name,
       string_agg(privilege_type, ', ' ORDER BY privilege_type) AS permisos
FROM information_schema.table_privileges
WHERE grantee = 'anna'                    -- o 'lectors', o treure el WHERE
GROUP BY grantee, table_schema, table_name
ORDER BY table_schema, table_name;
 
-- Qui té permisos sobre una taula concreta
SELECT grantee, privilege_type, is_grantable
FROM information_schema.table_privileges
WHERE table_schema = 'vendes' AND table_name = 'clients';
 
-- Permisos a nivell de columna
SELECT grantee, table_name, column_name, privilege_type
FROM information_schema.column_privileges
WHERE table_schema = 'vendes' AND grantee NOT IN ('postgres');
```
 
### Comprovar un permís concret (retorna true/false)
 
```sql
SELECT has_database_privilege('anna', 'botiga', 'CONNECT');
SELECT has_schema_privilege('anna', 'vendes', 'USAGE');
SELECT has_table_privilege('anna', 'vendes.clients', 'SELECT');
SELECT has_column_privilege('anna', 'vendes.clients', 'email', 'UPDATE');
SELECT has_sequence_privilege('anna', 'vendes.clients_id_seq', 'USAGE');
SELECT pg_has_role('anna', 'lectors', 'MEMBER');
```
 
### Objectes que pertanyen a un usuari
 
```sql
-- Taules
SELECT schemaname, tablename FROM pg_tables WHERE tableowner = 'anna';
 
-- Qualsevol relació (taules, vistes, seqüències, índexs...)
SELECT n.nspname AS esquema, c.relname AS objecte, c.relkind AS tipus
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE pg_get_userbyid(c.relowner) = 'anna';
-- relkind: r = taula, v = vista, m = vista materialitzada, S = seqüència, i = índex
```
 
### Connexions i configuració d'accés
 
```sql
-- Qui està connectat ara mateix i des d'on
SELECT usename, datname, client_addr, application_name, state, backend_start
FROM pg_stat_activity
WHERE usename IS NOT NULL;
 
-- Tancar la connexió d'un usuari
SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = 'anna';
 
-- Regles de pg_hba.conf tal com les ha carregat el servidor (amb errors, si n'hi ha)
SELECT line_number, type, database, user_name, address, netmask, auth_method, error
FROM pg_hba_file_rules;
 
-- Paràmetres de connexió
SELECT name, setting FROM pg_settings
WHERE name IN ('listen_addresses', 'port', 'password_encryption', 'max_connections');
 
-- Usuaris que encara tenen contrasenya MD5 (cal ser superusuari) → migrar a SCRAM
SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';
```
 
---
 
## 13. Importar i exportar dades (`\i`, `COPY`, `\copy`)
 
### Executar scripts SQL
 
```sql
\i /home/roger/scripts/botiga.sql     -- executa un fitxer .sql (ruta absoluta o relativa al directori actual)
\ir scripts/dades.sql                 -- ruta relativa al fitxer que s'està executant (útil dins d'altres scripts)
\cd /home/roger/scripts               -- canviar el directori de treball de psql
\o resultat.txt                       -- enviar la sortida de les consultes a un fitxer
\o                                    -- tornar a la sortida per pantalla
```
 
```bash
# Des del shell
psql -U anna -d botiga -f botiga.sql                     # executar un script
psql -U anna -d botiga -v ON_ERROR_STOP=1 -f botiga.sql  # aturar-se al primer error
psql -U anna -d botiga -1 -f botiga.sql                  # tot en una sola transacció
psql -U anna -d botiga < botiga.sql                      # alternativa amb redirecció
```
 
### `COPY` vs `\copy`
 
| | `COPY` (SQL) | `\copy` (meta-ordre de psql) |
|---|---|---|
| On és el fitxer | Al **servidor** | Al **client** (l'equip on s'executa psql) |
| Qui llegeix/escriu | El procés de PostgreSQL (usuari `postgres` del SO) | L'usuari que executa psql |
| Permisos necessaris | Superusuari o rol `pg_read_server_files` / `pg_write_server_files` | Només permís sobre la taula |
| Ús típic | Càrregues al mateix servidor | Connexions remotes des de la LAN |
 
### Importar (CSV → taula)
 
```sql
-- Al servidor (ruta del servidor)
COPY vendes.clients (nom, email)
FROM '/var/lib/postgresql/import/clients.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ';', ENCODING 'UTF8');
 
-- Des del client (ruta local; tot en una sola línia)
\copy vendes.clients (nom, email) FROM 'clients.csv' WITH (FORMAT csv, HEADER true, DELIMITER ';')
 
-- Valors buits com a NULL i cometes personalitzades
\copy vendes.clients FROM 'clients.csv' WITH (FORMAT csv, HEADER true, NULL '', QUOTE '"')
```
 
```sql
-- Ometre les files amb errors de tipus (PG17+) i limitar-ne el nombre (PG18)
COPY vendes.clients (nom, email) FROM '/var/lib/postgresql/import/clients.csv'
WITH (FORMAT csv, HEADER true, ON_ERROR ignore, REJECT_LIMIT 10, LOG_VERBOSITY verbose);
```
 
### Exportar (taula / consulta → CSV)
 
```sql
-- Taula sencera
\copy vendes.clients TO 'clients_export.csv' WITH (FORMAT csv, HEADER true, DELIMITER ';')
 
-- Resultat d'una consulta
\copy (SELECT nom, email FROM vendes.clients WHERE alta >= '2026-01-01') TO 'clients_2026.csv' WITH (FORMAT csv, HEADER true)
 
-- Al servidor
COPY vendes.clients TO '/var/lib/postgresql/export/clients.csv' WITH (FORMAT csv, HEADER true);
```
 
> **Recorda:** `\copy` s'ha d'escriure en **una sola línia** i no cal acabar-la amb `;` (és una meta-ordre de psql, no una sentència SQL). A la llista de columnes, posa només les que hi ha al CSV: les columnes `IDENTITY` i les que tenen `DEFAULT` s'omplen soles.
 
### Còpia de seguretat i restauració d'una BBDD (complement)
 
```bash
pg_dump -U postgres -d botiga -f botiga.sql             # còpia en SQL pla (es restaura amb psql -f o \i)
pg_dump -U postgres -d botiga -Fc -f botiga.dump        # format personalitzat (comprimit)
pg_restore -U postgres -d botiga_nova botiga.dump       # restaurar format personalitzat
pg_dumpall -U postgres --roles-only -f rols.sql         # exportar només usuaris i rols
```
 
---
 
## 14. Exemple complet (de zero a usuari funcionant)
 
```sql
-- Com a postgres
CREATE ROLE lectors NOLOGIN;
CREATE ROLE anna LOGIN PASSWORD 'CONTRASENYA';
CREATE DATABASE botiga OWNER postgres;
REVOKE CONNECT ON DATABASE botiga FROM PUBLIC;
GRANT CONNECT ON DATABASE botiga TO lectors;
\c botiga
CREATE SCHEMA vendes;
CREATE TABLE vendes.productes (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, nom text);
GRANT USAGE ON SCHEMA vendes TO lectors;
GRANT SELECT ON ALL TABLES IN SCHEMA vendes TO lectors;
ALTER DEFAULT PRIVILEGES IN SCHEMA vendes GRANT SELECT ON TABLES TO lectors;
GRANT lectors TO anna;
```
 
```bash
# Des d'un equip de la LAN
psql -h 192.168.1.10 -U anna -d botiga -c "SELECT * FROM vendes.productes;"
```
 
