# HR APEX Application

A demo **Oracle APEX** application built on the Oracle HR sample schema. It includes a request approval process based on APEX
Workflow and approval tasks.

## Live Demo (read only)

[HR App Demo](https://gb6b1483a83d755-weblogicdb19c.adb.eu-milan-1.oraclecloudapps.com/ords/r/hr_dev/hr-app/home?session=13130930594656) 🚀

## Content

| Path | Content |
|---|---|
| `export/f101.zip` | Application export (22 pages, APEX 24.1.7) |
| `export/f102.zip` | Application export (19 pages, APEX 24.1.0) |
| `sql/purge_tasks.sql` | Removes development workflow instances and deletes **all rows** of the `requests` table |

Each archive contains the SQL export and a readable YAML version of the application.

## Installation

1. Install the [Oracle HR sample schema](https://github.com/oracle-samples/db-sample-schemas).
2. Create an APEX workspace (APEX 24.1 or later) associated with the `HR` schema.
3. Extract an archive and import its `.sql` file from **App Builder > Import**.

The application also uses objects that are not part of the standard HR schema, such as the `requests` table. Their scripts are in
the companion project [hr-app-forms](https://github.com/radicle-it/hr-app-forms), under `sql/`.

## License

See [LICENSE](LICENSE).
