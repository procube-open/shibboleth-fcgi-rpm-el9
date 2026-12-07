# shibboleth-fcgi-rpm-el9

EL9 向け Shibboleth SP 3.6.1 の FastCGI 対応 RPM をビルドします。
OpenSAML 3.3.2、XMLTooling 3.3.1 と対応するスキーマを同梱します。

```sh
docker build -t shibboleth-fcgi-rpm-el9 .
mkdir -p RPMS
docker run --rm -v "$(pwd)/RPMS:/home/builder/rpmbuild/RPMS" shibboleth-fcgi-rpm-el9
```

出力先はコンテナ内のビルドユーザー（UID/GID 111）が書き込める必要があります。