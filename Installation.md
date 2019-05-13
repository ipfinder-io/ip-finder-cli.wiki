# How install [ipfinder](https://github.com/ipfinder-io/ip-finder-cli/)

### Via composer
First, download the IPfinder cli using Composer:
```php
composer global require ipfinder-io/ip-finder-cli
```
Make sure to place composer's system-wide vendor bin directory in your `$PATH` so the IPfinder executable can be located by your system. This directory exists in different locations based on your operating system; however, some common locations include:
- macOS: `$HOME/.composer/vendor/bin`
- GNU / Linux Distributions: `$HOME/.config/composer/vendor/bin`
- Windows: `%USERPROFILE%\AppData\Roaming\Composer\vendor\bin`
### Linux Distributions / macOS
download the IPfinder cli using from github using curl
```bash
## using curl
$ curl -LO https://github.com/ipfinder-io/ip-finder-cli/releases/download/v1.0.0/ipfinder.phar
## using wget
$ wget https://github.com/ipfinder-io/ip-finder-cli/releases/download/v1.0.0/ipfinder.phar 
$ chmod +x ipfinder.phar
$ sudo mv ipfinder.phar /usr/bin/ipfinder
$ ipfinder -h
```
## Windows
1.  Download [IPFINDER PHAR](https://github.com/ipfinder-io/ip-finder-cli/releases/download/v1.0.0/ipfinder.phar) from github
2.  Create a directory for PHP binaries; e.g., `C:\bin`
3.  Open a command line (e.g., press **Windows+R** » type `cmd` » ENTER)
4.  Create a wrapping batch script (results in `C:\bin\ipfinder.cmd`):
```bash
C:\Users\username> cd C:\bin
C:\bin> echo @php "%~dp0ipfinder.phar" %* > ipfinder.cmd
C:\bin> exit
```
5. Open a new command line and confirm that you can execute IPfinder from any path:
```bash
C:\Users\username> ipfinder --help
````