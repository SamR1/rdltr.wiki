## Requirements

- Python 3.6+
- SQLite
  
## Installation

- install from pip
```bash
$ pip install rdltr
```

- if needed, the default configuration can be changed by initializing environment variables:

| variable         | description                           | app default value               |
|------------------|---------------------------------------|---------------------------------|
| `RDLTR_SETTINGS` | application configuration             | "rdltr.config.ProductionConfig" |
| `RDLTR_DB_URL`   | database location                     | current path + "/rdltr.db"      |
| `RDLTR_LOG`      | application log file                  | current path + "/rdltr.log"     |
| `RDLTR_HOST`     | host used by gunicorn                 | localhost                       |
| `RDLTR_PORT`     | posrt used by gunicorn                | 5000                            |
| `RDLTR_WORKERS`  | number of workers spawned by gunicorn | [calculated](http://docs.gunicorn.org/en/stable/custom.html) |

- initialize the database 
```bash
$ rdltr_db
```

- run the application
```bash
$ rdltr
```
