This page is intended to cover the support of the installation of Erlang with the package from the official repositories of some Linux distributions. This supported versions have been tested with each commit thanks to [Travis CI](http://travis-ci.com/)

## Debian

  - Bullseye: [`erlang 22.3`](https://packages.debian.org/bullseye/erlang). Tested, work.
  - Buster: [`erlang 21.2.6`](https://packages.debian.org/buster/erlang). Tested, work.
  - Stretch: [`erlang 19.2.1`](https://packages.debian.org/stretch/erlang) It can't be tested due it isn't available on Travis CI. If someone wants to confirm it works fine with this version, please [open an issue](https://github.com/ivanhercaz/extldr/issues/new), although it should work.
  - Jessie: [`erlang 17.3`](https://packages.debian.org/jessie/erlang). Tested, work.

### Instructions

Just install `erlang` using `apt` or `apt-get`: `apt install erlang`.