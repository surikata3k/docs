# CheatSheet PostgreSQL 18 — Administració bàsica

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

## 12. Exemple complet (de zero a usuari funcionant)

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
