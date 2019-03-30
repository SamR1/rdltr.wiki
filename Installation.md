## Requirements

- Python 3.6+
- SQLite
  
## Installation

### from PyPI
`TODO`

### from GitHub

- Clone this repo:
```bash
$ git clone https://github.com/SamR1/rdltr.git
$ cd rdltr
```
- Update **Makefile.config** file if needed 

- Install Python virtualenv and related packages and initialize the database:
```bash
$ make install
$ make upgrade-db
```

- Start the server:
```bash
$ make run
```
Open http://localhost:5000

### Configuration

The following environment variables are used:

| variable         | description                           | app default value               |
|------------------|---------------------------------------|---------------------------------|
| `RDLTR_SETTINGS` | application configuration             | "rdltr.config.ProductionConfig" |
| `RDLTR_DB_URL`   | database location                     | current path + "/rdltr.db"      |
| `RDLTR_LOG`      | application log file                  | current path + "/rdltr.log"     |
| `RDLTR_HOST`     | host used by gunicorn                 | localhost                       |
| `RDLTR_PORT`     | posrt used by gunicorn                | 5000                            |
| `RDLTR_WORKERS`  | number of workers spawned by gunicorn | [calculated](http://docs.gunicorn.org/en/stable/custom.html) |
