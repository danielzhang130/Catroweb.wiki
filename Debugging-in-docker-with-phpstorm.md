/etc/php/7.4/[cli|apache2]/php.ini

xdebug.mode=coverage
xdebug.remote_enable=on
xdebug.remote_host = host.docker.internal

service apache2 reload (not restart)

run phpunit from cli and connect to phpstorm

~/.bashrc

export XDEBUG_CONFIG=idekey=session_name
export PHP_IDE_CONFIG=serverName=localhost