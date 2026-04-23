# [L]inux [E]ngine-X [M]ariaDB [P]HP Install[er]

<p align="center">
  <img src="/.github/assets/lemper-logo.svg?raw=true" alt="Served by LEMPer Stack © @joglomedia"/>
</p>

<p align="center">
<a href="https://github.com/joglomedia/LEMPer/releases"><img src="https://img.shields.io/github/v/tag/joglomedia/LEMPer?label=version" alt="LEMPer version"></a>
<a href="https://github.com/joglomedia/LEMPer/stargazers"><img src="https://img.shields.io/github/stars/joglomedia/LEMPer.svg" alt="GitHub stars"></a>
<a href="https://github.com/joglomedia/LEMPer/network"><img src="https://img.shields.io/github/forks/joglomedia/LEMPer.svg" alt="GitHub forks"></a>
<a href="https://github.com/joglomedia/LEMPer/issues"><img src="https://img.shields.io/github/issues/joglomedia/LEMPer.svg" alt="GitHub issues"></a>
<a href="https://github.com/joglomedia/LEMPer/actions/workflows/main.yml"><img src="https://github.com/joglomedia/LEMPer/actions/workflows/main.yml/badge.svg" alt="GitHub CI"></a>
<a href="https://raw.githubusercontent.com/joglomedia/LEMPer/master/LICENSE.md"><img src="https://img.shields.io/badge/license-GPLv3-blue.svg" alt="GitHub license"></a>
</p>

<p align="center">
LEMPer stands for Linux, Engine-X (Nginx), MariaDB and PHP installer written in Bash script, also known as LEMP / LNMP installer. This is just a small toolset (a bunch collection of scripts) that I use to deploy and manage LEMP stack on Debian and Ubuntu server. LEMPer is crafted to support wide-range PHP framework & CMS. It is available as <em>Free Alternative</em> to the paid control panel such as cPanel, Plesk, CloudWays, Ploi, RunCloud, ServerPilot, etc.
</p>

## David's Additions
Current defaults are intentionally conservative and assume a fresh install may already have some system-level concerns handled outside LEMPer.

- SSH hardening, firewall/Fail2ban, Postfix/Dovecot management, Python version management, locale/timezone changes, hostname changes, swap creation, and kernel tuning are skipped unless explicitly enabled. System-level mutations are opt-in via `CHANGE_*` flags.

## Minimal modern app baseline

The default baseline is now aligned to a modern PHP app stack:

- **Nginx:** stable branch, intended for **1.24+**, with HTTP/2 on SSL vhosts.
- **PHP:** **PHP 8.4 FPM** by default.
- **PHP extensions:** baseline includes `pdo_mysql` (via `php*-mysql`), `mbstring`, `curl`, `gd`, `xml`, `zip`, `intl`, `bcmath`, `redis`, `igbinary`, and `opcache`.
- **Database:** **MariaDB 11.4+** by default, with generated InnoDB tuning aimed at high buffer-pool usage on dedicated app hosts.
- **Redis:** stable Redis repository install, used by default for PHP session storage once Redis is installed.

### PHP-FPM sizing quick start (PHP 8.4)

Use this as a starting rule of thumb: reserve about **25–35% RAM** for OS + Nginx + MariaDB + Redis, then size PHP-FPM from the remaining memory. A practical first pass is:

- `pm = dynamic`
- `pm.max_children ≈ PHP RAM budget / ~80 MB per worker`
- `pm.start_servers ≈ 25% of max_children`
- `pm.min_spare_servers ≈ 15% of max_children`
- `pm.max_spare_servers ≈ 35% of max_children`

Example starting points (tune from real usage, not as fixed guarantees):
LEMPer's shipped PHP 8.4 defaults match the 4 GB row below (`pm.max_requests = 500`).
These values assume one active PHP-FPM pool; if you run multiple pools on the same host, size each pool more conservatively.

| Host RAM | `pm.max_children` | `pm.start_servers` | `pm.min_spare_servers` | `pm.max_spare_servers` |
| --- | ---: | ---: | ---: | ---: |
| 2 GB | 8 | 2 | 1 | 3 |
| 4 GB | 16 | 4 | 2 | 6 |
| 8 GB | 32 | 8 | 4 | 12 |
| 16 GB | 64 | 16 | 8 | 24 |

### Default user: www-user

The default user is set to `www-user` instead of `lemper`.

| Aspect | Standard Ubuntu | LEMPer |
| --- | --- | --- |
| Config Location | `/etc/nginx/sites-available/` | `/etc/nginx/sites-available/` (same) |
| Web Root | `/var/www/{domain}/` | `/home/{www-user}/webapps/{domain}/` |
| Ownership | `www-data:www-data` | `{www-user}:{www-user}` |
| Logs | `/var/log/nginx/{domain}_access.log` | `/home/{www-user}/webapps/{domain}/access_log` |

## Features

- Nginx - A high performance web server and a reverse proxy server.
  - Community package from [Ondrej repo](https://launchpad.net/~ondrej/+archive/ubuntu/nginx) or @eilandert's [MyGuard repo](https://deb.myguard.nl/nginx-modules/) with built-in modules.
  - Custom build from [source](https://github.com/nginx/nginx) featured with :
    - [Brotli module](https://github.com/google/ngx_brotli.git) an alternative compression to Gzip
    - [Lua Nginx module](https://github.com/openresty/lua-nginx-module) with LuaJIT 2 library
    - FastCGI [cache purge module](https://github.com/nginx-modules/ngx_cache_purge.git) for atomic cache purging
    - Customizable SSL library: OpenSSL (default), LibreSSL, and BoringSSL
    - and much more useful 3rd-party modules.
  - Pre-configured optimization for low-end VPS/cloud server. Need reliable VPS/cloud server? Get one from [DigitalOcean](https://masedi.net/l/digitalocean/), [UpCloud](https://masedi.net/l/upcloud/), or [Vultr](https://masedi.net/l/vultr/).
  - Nginx virtual host (vhost) configuration optimized for WordPress and several PHP Frameworks.
  - Support HTTP/2 natively for your secure website.
  - Free SSL certificates from [Let's Encrypt](https://letsencrypt.org/).
  - Get an A+ grade on several SSL Security Test ([Qualys SSL Labs](https://www.ssllabs.com/ssltest/analyze.html?d=masedi.net), [ImmuniWeb](https://www.immuniweb.com/ssl/?id=bVrykFnK), and Wormly).
- PHP - Most used language that [powers 78.9% of all websites](https://w3techs.com/technologies/details/pl-php) around the universe.
  - Community package from [Ondrej's PHP repository](https://launchpad.net/~ondrej/+archive/ubuntu/php).
  - Multiple PHP versions ~7.1 [EOL]~, ~7.2 [EOL]~, ~7.3 [EOL]~, ~7.4 [EOL]~, ~8.0 [EOL]~, 8.1 [SFO], 8.2 [SFO], 8.3 [Stable], 8.4 [Latest].
  - Run PHP as user who own the file (Multi-user isolation via FPM pool).
  - Feel the faster Nginx with secure multi-user environment like a top-notch shared hosting.
  - Supported PHP Framework and CMS:
    - Vanilla PHP: default,
    - Framework: codeigniter, laravel, lumen, phalcon, symfony,
    - Content Management: drupal, wordpress, wordpress-ms (multi-site),
    - Web Application: mautic, owncloud, roundcube, sendy, and
    - more coming soon.
  - PHP Zend OPcache.
  - PHP Loader, ionCube & SourceGuardian.
- SQL database with MariaDB (MySQL drop-in replacement) or PostgreSQL.
- NoSQL database with MongoDB.
- Key-value store database with Redis.
- In-memory cache with Memcached.
- FTP server with VSFTPD or Pure-FTPd.
- Web-based administration tools:
  - [Adminer](https://www.adminer.org/) web-based SQL & MongoDB database manager (PhpMyAdmin replacement).
  - [phpRedisAdmin](https://github.com/erikdubbelboer/phpRedisAdmin) web-based Redis database manager.
  - [phpMemcachedAdmin](https://github.com/elijaa/phpmemcachedadmin) web-based Memcached manager.
  - [TinyFileManager](https://github.com/joglomedia/tinyfilemanager) alternative web-based filemanager (Experimental).

## HTTP/3 Support

**HTTP/3 is not enabled by default.** Requires building Nginx from source with a QUIC-enabled SSL library (QuicTLS, LibreSSL 3.9.2+, or BoringSSL), plus manual vhost configuration and firewall allowing UDP port 443.

## Setting Up

- Ensure that you have git installed.
- Clone LEMPer Git repositroy, ```git clone https://github.com/joglomedia/LEMPer.git```
- Enter LEMPer directory
- Checkout to the desired version, ```git checkout 2.x.x```
- Make a copy of .env.dist to .env ```cp .env.dist .env``` and replace the values

### Install LEMPer Stack

```bash
sudo apt-get install git && \
git clone -q https://github.com/joglomedia/LEMPer.git && \
cd LEMPer && \
cp -f .env.dist .env && \
sudo ./install.sh
```

### Remove LEMPer Stack

```bash
sudo ./remove.sh
```

### LEMPer Command Line Administration Tool

LEMPer packed with friendly command line tool which makes your LEMPer stack administration much easier. These command line tool called Lemper CLI (lemper-cli) for creating new virtual host and managing existing LEMPer stack.

#### Common Commands

**Add a Site:**
```bash
sudo lemper-cli site add -u username -d example.com -f wordpress --install-app
```

**Manage Site (SSL, Cache):**
```bash
sudo lemper-cli site mod --enable-ssl example.com
sudo lemper-cli site mod --enable-fastcgi-cache example.com
```

**Manage Database:**
```bash
sudo lemper-cli db add -u dbuser -d dbname
```

#### Detailed Usage

Here are some examples of using LEMPer CLI.

##### LEMPer CLI add new vhost / website

```bash
lemper-cli site add -u ${USER} -d example.test -f wordpress \
-w ${HOME}/webapps/example.test --install-app
```

:warning: For local/development environment, in order to make the test domain (e.g. example.test) working as expected, you need to do a small workaround by modifying the `/etc/hosts` file. By adding the local domain name to the hosts file and assign it with local/private IP address.

Since version 2.4.0, this workaround could be done via `lemper-cli` by passing `--ipv4` parameter and assign it with private IP address, as below:

```bash
lemper-cli site add -u ${USER} -d example.test -f wordpress \ 
-w ${HOME}/webapps/example.test --ipv4=127.0.10.1 --install-app
```

For more info

```bash
lemper-cli site add --help
```

##### LEMPer CLI manage vhost / website

Example, enable SSL

```bash
sudo lemper-cli site mod --enable-ssl example.test
```

Example, enable FastCGI cache

```bash
sudo lemper-cli site mod --enable-fastcgi-cache example.test
```

For more info

```bash
sudo lemper-cli site mod --help
```

##### for more help

```bash
sudo lemper-cli help
```

Note: LEMPer CLI automagically create new PHP-FPM user's pool configuration if it doesn't exists. You must add the user account first.

### Web-based Administration

You can access pre-installed web-based administration tools here.

```bash
http://YOUR_IP_ADDRESS:8082/lcp/
```

Adminer (Web-based SQL database manager)

```bash
http://YOUR_IP_ADDRESS:8082/lcp/dbadmin/
```

TinyFileManager (Web-based file manager)

```bash
http://YOUR_IP_ADDRESS:8082/lcp/filemanager/
```

## Development Conventions

LEMPer follows these conventions to ensure code quality, reliability, and maintainability:

- **Safe Shell Scripting:** Scripts use `set -e -o pipefail` to ensure errors are caught immediately and prevent silent failures.
- **Root Elevation:** Most scripts include a `requires_root` check and will automatically re-run with `sudo` if needed to ensure proper permissions.
- **Environment Management:** Global variables are loaded from `/etc/lemper/lemper.conf` (created during install) or local `.env` files for consistent configuration.
- **Modularity:** Common logic is abstracted into `scripts/utils.sh`. Reusable modules for CLI commands are stored in `lib/` for maintainability.
- **Validation:** Nginx configurations are validated using `nginx -t` before restarts to prevent configuration errors from bringing down services.
- **Idempotency:** Installers check for existing installations to avoid redundant operations unless `--force` flag is used, ensuring safe re-runs.

## TODOs

- [x] Add support for Debian (Bullseye, Bookworm) & Ubuntu (Bionic, Focal, Jammy) distro
- [x] Add custom build latest [Nginx](https://nginx.org/en/) from source
- [x] Add [Let's Encrypt SSL](https://letsencrypt.org/)
- [x] Add network security (iptable rules, firewall configurator, else?)
- [x] Add database backup tool (Mariabackup, Percona Xtrabackup, else?)
- [x] Add PostgreSQL database (SQL object-relational database system)
- [x] Add Pure-FTPd installation as an alternative option to VSFTPD
- [x] Add enhanced security (AppArmor, cgroups, jailkit (chrooted/jail users), fail2ban, else?)
- [ ] Add CrowdSec a modern Host-based Intrusion Prevention System (modern-replacement for Fail2ban)
- [ ] Add NodeJS installation to support modern web frontend development
- [ ] Add file backup tool (Borg, Duplicati, Rclone, Restic, Rsnapshot, else?)
- [ ] Add server monitoring (Amplify, Monit, Nagios, else?)
- [ ] Add user account & hosting package management

Add your feature [request here](https://github.com/joglomedia/LEMPer/issues/new)!

## Security Vulnerabilities and Bugs

If you discover any security vulnerabilities or any bugs within _LEMPer Stack_, please open an [issue](https://github.com/joglomedia/LEMPer/issues/new).

## Contributing

- Fork it ([https://github.com/joglomedia/LEMPer/fork](https://github.com/joglomedia/LEMPer/fork))
- Create your feature branch (git checkout -b my-new-feature) or fix issue (git checkout -b fix-some-issue)
- Commit your changes (git commit -am 'Add some feature') or (git commit -am 'Fix some issue')
- Push to the branch (git push origin my-new-feature) or (git push origin fix-some-issue)
- Create a new Pull Request
- GitHub Workflows will be run to make sure that your changes does not have errors or warning

## Awesome People

**LEMPer Stack** is an open-source project licensed under the GNU GPLv3 license with its ongoing development made possible entirely by the support of all these smart and generous people, from code contributors to financial contributors. :purple_heart:

Thank you for considering contributing to this project!

### Project Maintainers

<table>
  <tbody>
    <tr>
        <td align="center" valign="top">
            <img width="125" height="125" src="https://github.com/joglomedia.png?s=150">
            <br>
            <strong>Edi Septriyanto</strong>
            <br>
            <a href="https://github.com/joglomedia">@joglomedia</a>
        </td>
     </tr>
  </tbody>
</table>

### Code Contributors

<a href="https://github.com/joglomedia/LEMPer/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=joglomedia/LEMPer" />
</a>

Made with [contributors-img](https://contrib.rocks).

### Financial Contributors

You can support development by using any of the methods below:

**[Buy Me a Bottle of Milk or a Cup of Coffee](https://paypal.me/masedi) !!**

## Licence

LEMPer Stack is open-source project licensed under the GNU GPLv3 license.

## Copyright

(c) 2014-2024 | [MasEDI.Net](https://masedi.net/)

### Enjoy LEMPer Stack ;)
