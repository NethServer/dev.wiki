# Requirements

- Apache 2
- PHP FPM
- PHP 7: https://www.softwarecollections.org/en/scls/rhscl/rh-php71/
- MariaDB 5.5
- PHP composer

# Installation

- Git clone https://github.com/tsolucio/corebos
- Empty db schema: default credentials "admin / admin"
- Privilege files
- Script for settings permissions
- Edit Corebos configuration file: `config.inc.php` (template)
- PHP configuration from documentation with these exceptions:
  - error_reporting E_ALL & ~ E_NOTICE & ~ E_WARNING & ~ E_DEPRECATED
  - display_errors off
  - post_max_size 256M
- Other options:
  - URL: /corebos
  - Docroot: /var/www/html/corebos
- HTTPS redirection

# Backup

- Storage folder should be inside the backup, move it under `/var/lib/nethserver/` or add it to the backup

# External resources

* http://corebos.org/documentation/doku.php?id=en:install550