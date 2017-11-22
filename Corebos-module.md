# Requirements

- Apache 2
- PHP FPM
- PHP 7: https://www.softwarecollections.org/en/scls/rhscl/rh-php71/
- MariaDB 5.5

# Installation

- Empty db schema
- Script for settings permissions
- Edit Corebos configuration file: `config.inc.php` (template)
- PHP configuration from documentation with these exceptions:
  - error_reporting E_ALL & ~ E_NOTICE & ~ E_WARNING & ~ E_DEPRECATED
  - display_errors off
  - post_max_size 256M
  - 

# External resources

* http://corebos.org/documentation/doku.php?id=en:install550