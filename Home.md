# import

```sh
#!/bin/sh
set -ex
VER=0.7
URL=https://gameoftrees.org/releases/
TMP=`mktemp`
trap "rm -f ${TMP}" EXIT
wget -O ${TMP} ${URL}got-${VER}.tar.gz
tar zxvf ${TMP} --strip 1
git add .
git commit -m "import v${VER}.0"
git tag v${VER}.0
git push
git push --tags
```