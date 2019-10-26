* Chromium version tracker

https://omahaproxy.appspot.com/

* Arch's build script

https://git.archlinux.org/svntogit/packages.git/tree/trunk/PKGBUILD?h=packages/chromium

* How to import minimized upstream Chromium code

```
./tools/import-upstream.sh
```
(Creates a branch at `chromium-<version>`)

* How to format code

(In Chromium source tree root directory)
```
clang-format --style=file -i net/tools/naive/*
./third_party/depot_tools/cpplint.py --root=src net/tools/naive/*
```