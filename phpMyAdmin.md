####Installing phpMyAdmin via Caddyfile
Requires `git` caddy extension

> Please note that initial cloning will take a long time.

Example configuration:
```
phpmyadmin.example.com {
  root /home/caddy/phpmyadmin.example.com/www
  git {
    repo     git@github.com:phpmyadmin/phpmyadmin
    branch   STABLE
    path     /
    interval 86400
  }
}
```

---