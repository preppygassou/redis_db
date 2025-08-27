# Redis Docker Setup

This is a simple Redis Docker setup using Docker Compose.

## Features

- Redis 7 Alpine (lightweight)
- Persistent data storage
- Custom configuration
- Network isolation
- Automatic restart policy
- Environment-based configuration

## Quick Start

1. **Set up environment variables:**
   ```bash
   cp env.example .env
   # Edit .env file and set your Redis password
   ```

2. **Start Redis:**
   ```bash
   docker-compose up -d
   ```

3. **Stop Redis:**
   ```bash
   docker-compose down
   ```

4. **View logs:**
   ```bash
   docker-compose logs -f redis
   ```

5. **Connect to Redis CLI:**
   ```bash
   docker exec -it redis_db redis-cli
   ```

## Configuration

### Environment Variables

Create a `.env` file based on `env.example`:

```bash
# Copy the example file
cp env.example .env

# Edit the .env file with your settings
nano .env
```

**Required variables:**
- `REDIS_PASSWORD`: Set your Redis password (default: `your_password_here`)

**Optional variables:**
- `REDIS_PORT`: Redis port (default: 6379)
- `REDIS_MAX_MEMORY`: Memory limit (default: 256mb)
- `REDIS_MAX_MEMORY_POLICY`: Memory policy (default: allkeys-lru)

### Ports

- **6379**: Redis default port

### Volumes

- `redis_data`: Persistent data storage
- `./redis.conf`: Custom Redis configuration

## Redis Configuration

The `redis.conf` file includes:

- **Memory limit**: 256MB
- **Persistence**: RDB snapshots + AOF
- **Security**: Password protection (commented out by default)
- **Performance**: Optimized for development

## Usage Examples

### Connect with redis-cli
```bash
# Connect without password
docker exec -it redis_db redis-cli

# Connect with password
docker exec -it redis_db redis-cli -a your_password_here
```

### Connect from your application
```bash
# Connection string
redis://localhost:6379

# With password
redis://:your_password_here@localhost:6379
```

### Basic Redis commands
```bash
# Set a key
SET mykey "Hello Redis"

# Get a key
GET mykey

# List all keys
KEYS *

# Check Redis info
INFO
```

## Security Notes

1. **Always create a `.env` file** based on `env.example`
2. **Use a strong password** in your `.env` file
3. **Never commit `.env` to version control** (it's in .gitignore)
4. Uncomment the `requirepass` line in `redis.conf` if using password
5. Consider using Docker secrets for production
6. Restrict network access as needed

## Troubleshooting

### Check if Redis is running
```bash
docker-compose ps
```

### View Redis logs
```bash
docker-compose logs redis
```

### Reset data
```bash
docker-compose down -v
docker-compose up -d
```

### Environment file issues
```bash
# Check if .env file exists
ls -la .env

# Verify environment variables are loaded
docker-compose config
```

## Production Considerations

For production use, consider:

- Using Redis Cluster for high availability
- Implementing proper backup strategies
- Setting up monitoring and alerting
- Using Docker secrets for sensitive data
- Configuring proper resource limits
- Setting up SSL/TLS encryption 