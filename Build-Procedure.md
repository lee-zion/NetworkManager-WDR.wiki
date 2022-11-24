Welcome to the NetworkManager-WDR wiki!

## How to build?
- Referenced from `.gitlab-ci.yml`

- Modify source code as desired
  - In my case, modified `src/supplicant/nm-supplicant-interface.c:L2701` as below:
```
g_variant_builder_add (&builder, "{sv}", "go_intent", g_variant_new_int32 (15));
```

- Modify run script
  - Due to an error from enabling `W_ERROR` option, build failed by treating warnings as errors
  - By modifying the argument in `contrib/scripts/nm-ci-run.sh:L57`, warnings are ignored

```
_WITH_WERROR=0
```

- Run commands below

```
apt-get update
NM_INSTALL="apt-get -qq install -y" ./contrib/debian/REQUIRED_PACKAGES
dbus-uuidgen --ensure
sed -i 's/^# \(pl_PL.UTF-8 .*\)$/\1/p' /etc/locale.gen ; true
locale-gen pl_PL.UTF-8
pip3 install meson
contrib/scripts/nm-ci-install-valgrind-in-ubuntu1604.sh
uname -a
locale -a
env
meson --version
! which dpkg || dpkg -l
! which yum  || yum list installed
git clean -fdx ; BUILD_TYPE=autotools CC=gcc   WITH_DOCS=1 WITH_VALGRIND=1 contrib/scripts/nm-ci-run.sh
git clean -fdx ; BUILD_TYPE=meson     CC=gcc   WITH_DOCS=1 WITH_VALGRIND=1 contrib/scripts/nm-ci-run.sh
rm -rf /tmp/nm-docs-html; mv build/INST/share/gtk-doc/html /tmp/nm-docs-html
git clean -fdx ; BUILD_TYPE=autotools CC=clang WITH_DOCS=0 contrib/scripts/nm-ci-run.sh
git clean -fdx ; BUILD_TYPE=meson     CC=clang WITH_DOCS=0 contrib/scripts/nm-ci-run.sh
git clean -fdx ; ! grep -q '^NAME=.*\(Fedora\|CentOS\)' /etc/os-release || ./contrib/fedora/rpm/build_clean.sh -g -w crypto_gnutls -w debug -w iwd -w test -W meson
git clean -fdx ; ! grep -q '^NAME=.*\(Fedora\)'         /etc/os-release || ./contrib/fedora/rpm/build_clean.sh -g -w crypto_gnutls -w debug -w iwd -w test -w meson
git clean -fdx ; test "$NM_BUILD_TARBALL" != 1 || ( ./contrib/fedora/rpm/build_clean.sh -r && mv ./NetworkManager-1*.tar.xz /tmp/ && mv ./contrib/fedora/rpm/latest/SRPMS/NetworkManager-1*.src.rpm /tmp/ )
git clean -fdx
mv /tmp/nm-docs-html ./docs-html
test "$NM_BUILD_TARBALL" != 1 || mv /tmp/NetworkManager-1*.tar.xz /tmp/NetworkManager-1*.src.rpm ./
```