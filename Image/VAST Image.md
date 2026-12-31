```
[adm_irfant@pbld0001 ~]$ cd /localData/adm_irfant
[adm_irfant@pbld0001 adm_irfant]$ git clone git@github.com:dugeo/buildbarn.git
[adm_irfant@pbld0001 buildbarn]$ cd /localData/adm_irfant/buildbarn/packages/el9/vastnfs
[adm_irfant@pbld0001 vastnfs]$ ls
4.0.34  4.0.35  4.5.1  4.5.10
[adm_irfant@pbld0001 vastnfs]$ mkdir 4.5.13 && cd 4.5.13
[adm_irfant@pbld0001 4.5.13]$ ln -s ../../../../scripts/build-251014.sh build.sh
[adm_irfant@pbld0001 4.5.13]$ cp ../4.0.35/{build.yml,mock.cfg} .
[adm_irfant@pbld0001 4.5.13]$ rpkg clone el9/vastnfs distgit
[adm_irfant@pbld0001 4.5.13]$ cd distgit/
[adm_irfant@pbld0001 distgit]$ ls
sources  vastnfs.spec
[adm_irfant@pbld0001 distgit]$ curl -fO https://vastnfs.vastdata.com/version/4.5.13/source/vastnfs-4.5.13.tar.xz

[adm_irfant@pbld0001 distgit]$ sed -i 's/_version 4.5.10/_version 4.5.13/' vastnfs.spec
[adm_irfant@pbld0001 distgit]$ grep 'define _version' vastnfs.spec
%{!?_version: %define _version 4.5.13}

[adm_irfant@pbld0001 distgit]$ cat sources
SHA512 (vastnfs-4.5.10.tar.xz) = efabff7962598f6c14d7d2ea4a5a97924b47b5e08616b23984a956b970ac01052634b9d17fc4ef6f0f8323ebf77bc59b9180d7e13a9cf92947142eb43d987918
[adm_irfant@pbld0001 distgit]$ xz -t vastnfs-4.5.13.tar.xz && echo OK
OK
[adm_irfant@pbld0001 distgit]$ rpkg upload vastnfs-4.5.13.tar.xz

[adm_irfant@pbld0001 distgit]$ sed -i '/vastnfs-4.5.10/d' sources
[adm_irfant@pbld0001 distgit]$ cat sources
SHA512 (vastnfs-4.5.13.tar.xz) = 6b4a8fc31a57bc287ed90c7551033a0465cb1a6807c385dac17af861abba757279658fdb261ba28c02e50da10b9cb48af7354b7e020862b14bad6f4217f6688e



```