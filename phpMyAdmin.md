### Installing phpMyAdmin via Caddyfile   
Requires `http.git` caddy extension

> Please note that initial cloning will take a long time.

Example configuration:
```
phpmyadmin.example.com {
  root /var/www/phpmyadmin.example.com/
  git {
    repo     git@github.com:phpmyadmin/phpmyadmin
    branch   STABLE
    path     /
    interval 86400
  }
}
```