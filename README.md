# atrisk

atrisk is a web application that supports information security risk management: you describe an organization and its assets, record threats and controls, and assess the resulting risks. The interface is in Russian.

## Running atrisk locally

atrisk is built with [Play Framework](https://www.playframework.com) 1.2.4 and stores its data in MySQL.

1. Create an empty database named `atrisk`:

   ```sql
   CREATE DATABASE atrisk CHARACTER SET utf8;
   ```

2. Set `db.url`, `db.user`, and `db.pass` in `conf/application.conf` to match your MySQL server.

3. Run the application in development mode, on a port that doesn't need administrator rights:

   ```bash
   play run --%dev --http.port=9000
   ```

4. Open `http://localhost:9000` and register a user.

In development mode, tables are created and updated for you (`jpa.ddl=update`). In production mode, which is the default, they are not (`jpa.ddl=none`), and the application listens on port 80.

Don't make atrisk available on a public network as it is. The check that a user is logged in is commented out in `RiskController`, and `conf/application.conf` is committed with its `application.secret` and `application.salt`.

## Pages

| Page | Path | What you do there |
| --- | --- | --- |
| Overview | `/main` | See the current scope |
| Context | `/context` | Name the organization, its boundaries, and its main aim |
| Assets | `/asset` | Add primary assets (information, processes) and supporting assets (hardware, software, networks, personnel, sites, organization), and bind them to each other |
| Threats | `/threat` | Add threats and bind them to supporting assets |
| Controls | `/control` | Add controls, bind them to supporting assets, and mark them as implemented and effective |
| Risks | `/risk` | Assess the damage for each pair of a supporting asset and a threat bound to it |
| Treatment plan | `/treatment` | Nothing yet: the page is empty |

All paths, including the JSON API under `/api`, are listed in `conf/routes`.

## External services

- Asset names are translated into English with Microsoft Translator to suggest icons. If the translation fails, the original name is used. Suggestions come from the `Icon` table, which `IconHelper.init()` fills. Nothing calls it yet, so a new database has no suggestions.
- Icons are loaded from the address in `external.fugue.path`.
