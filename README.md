# MySQL Test Database

This repository contains a docker orchestration to create a test environment with a local MySQL Server.

## Requirements

* Up and running Docker Host and Docker Compose v2
* **Do NOT use this Container in production environments** without further configuration!

## Local development

Start with `docker compose up -d`. Watch `docker compose logs -f db` until the server accepts connections. The published port is limited to this machine. Run `docker compose down` to stop the service and keep the database in `mysql-db/`.

## Info

* MySQL 5.7

* Connection String: 

  ```tcl
  Server=127.0.0.1;Database=db;Uid=user;Pwd=password;
  ```

* Stores the database data in a local folder: **mysql-db**

* Check docker-compose.yml for further information.

* [MySQL image documentation on Docker Hub](https://hub.docker.com/_/mysql)
