# Instalar
**Mac:** `redis-server /usr/local/etc/redis.conf`

# Iniciar
`$ ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents`

`$ redis-server /usr/local/etc/redis.conf`

# Test

`redis-cli ping`

# Ejecutar archivo 

`python redis.py`