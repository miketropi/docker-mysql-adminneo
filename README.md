# MySQL AdminNeo

A Docker Compose setup for running MySQL 8.0 with AdminNeo, a modern web-based database administration tool.

## Overview

This project provides a complete MySQL database environment with a web-based administration interface. It's perfect for local development, testing, or managing MySQL databases without installing database management tools locally.

## Features

- **MySQL 8.0**: Latest stable MySQL database server
- **AdminNeo**: Modern, lightweight web-based database administration tool
- **UTF8MB4 Support**: Full Unicode support with utf8mb4 character set
- **Persistent Storage**: Database data persists across container restarts
- **Easy Configuration**: Environment-based configuration via `.env` file

## Prerequisites

- Docker (version 20.10 or later)
- Docker Compose (version 2.0 or later)

## Quick Start

1. **Clone or navigate to the project directory**
   ```bash
   cd mysql-adminneo
   ```

2. **Create environment file**
   ```bash
   cp .env-exam .env
   ```

3. **Configure environment variables**
   Edit `.env` file and set your MySQL credentials:
   ```env
   MYSQL_ROOT_PASSWORD=your_secure_root_password
   MYSQL_DATABASE=your_database_name
   MYSQL_USER=your_username
   MYSQL_PASSWORD=your_secure_password
   ```

4. **Start the services**
   ```bash
   docker-compose up -d
   ```

5. **Access AdminNeo**
   Open your browser and navigate to:
   ```
   http://localhost:8000
   ```

## Configuration

### Environment Variables

The following environment variables can be set in your `.env` file:

| Variable | Description | Required |
|----------|-------------|----------|
| `MYSQL_ROOT_PASSWORD` | Root password for MySQL | Yes |
| `MYSQL_DATABASE` | Initial database to create | Yes |
| `MYSQL_USER` | MySQL user to create | Yes |
| `MYSQL_PASSWORD` | Password for the MySQL user | Yes |

### MySQL Configuration

- **Character Set**: UTF8MB4 (supports full Unicode including emojis)
- **Collation**: utf8mb4_unicode_ci
- **Timezone**: Asia/Ho_Chi_Minh (configurable in docker-compose.yml)

### Ports

- **AdminNeo**: `8000` (mapped to container port `8080`)
- **MySQL**: Not exposed externally (accessible only within Docker network)

## Usage

### Starting Services

```bash
docker-compose up -d
```

### Stopping Services

```bash
docker-compose down
```

### Viewing Logs

```bash
# All services
docker-compose logs -f

# MySQL only
docker-compose logs -f mysql

# AdminNeo only
docker-compose logs -f adminneo
```

### Accessing MySQL CLI

```bash
docker-compose exec mysql mysql -u root -p
```

Or with your custom user:
```bash
docker-compose exec mysql mysql -u $MYSQL_USER -p$MYSQL_PASSWORD $MYSQL_DATABASE
```

### Restarting Services

```bash
docker-compose restart
```

### Removing Everything (including volumes)

⚠️ **Warning**: This will delete all database data!

```bash
docker-compose down -v
```

## Connecting to MySQL

### From AdminNeo Web Interface

1. Navigate to `http://localhost:8000`
2. Use the following connection details:
   - **System**: MySQL
   - **Server**: `mysql`
   - **Username**: Your `MYSQL_USER` or `root`
   - **Password**: Your `MYSQL_PASSWORD` or `MYSQL_ROOT_PASSWORD`
   - **Database**: Your `MYSQL_DATABASE` (optional)

### From Other Docker Containers

If you have other services in the same Docker network, connect using:
- **Host**: `mysql`
- **Port**: `3306`
- **Username**: Your configured user
- **Password**: Your configured password

### From Host Machine

MySQL is not exposed to the host by default. To access from your host machine, you can:

1. Add port mapping to `docker-compose.yml`:
   ```yaml
   ports:
     - "3306:3306"
   ```

2. Connect using:
   - **Host**: `localhost`
   - **Port**: `3306`

## Project Structure

```
mysql-adminneo/
├── docker-compose.yml    # Docker Compose configuration
├── .env-exam             # Example environment variables
├── .env                  # Your environment variables (create from .env-exam)
├── .gitignore            # Git ignore rules
└── README.md             # This file
```

## Data Persistence

Database data is stored in a Docker volume named `mysql_data`. This ensures your data persists even if you stop or remove the containers.

To backup your data:
```bash
docker-compose exec mysql mysqldump -u root -p$MYSQL_ROOT_PASSWORD --all-databases > backup.sql
```

To restore from backup:
```bash
docker-compose exec -T mysql mysql -u root -p$MYSQL_ROOT_PASSWORD < backup.sql
```

## Troubleshooting

### Services won't start

1. Check if ports 8000 (and 3306 if exposed) are already in use
2. Verify your `.env` file exists and has all required variables
3. Check Docker logs: `docker-compose logs`

### Can't connect to MySQL

1. Ensure services are running: `docker-compose ps`
2. Wait a few seconds after starting - MySQL needs time to initialize
3. Verify credentials in `.env` file
4. Check MySQL logs: `docker-compose logs mysql`

### AdminNeo not accessible

1. Verify the service is running: `docker-compose ps`
2. Check AdminNeo logs: `docker-compose logs adminneo`
3. Ensure port 8000 is not blocked by firewall

## Security Notes

- ⚠️ **Never commit your `.env` file** - it contains sensitive credentials
- Use strong passwords for production environments
- This setup is intended for local development - for production, consider additional security measures
- MySQL root access is available - use with caution

## License

This project is provided as-is for local development purposes.

## Contributing

Feel free to submit issues or pull requests if you have suggestions for improvements.
