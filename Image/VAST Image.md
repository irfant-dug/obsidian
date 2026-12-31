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

[adm_irfant@pbld0001 distgit]$ grep 4.5.13 .gitignore
/vastnfs-4.5.13.tar.xz
[adm_irfant@pbld0001 distgit]$ grep 'define _version' vastnfs.spec
%{!?_version: %define _version 4.5.13}
[adm_irfant@pbld0001 distgit]$ grep KVERSION ../build.yml
    - --define "KVERSION {kernel}.{arch}"
      
[adm_irfant@pbld0001 distgit]$ cd ..
[adm_irfant@pbld0001 4.5.13]$ ls
build.sh  build.yml  distgit  mock.cfg
[adm_irfant@pbld0001 4.5.13]$ ./build.sh --kernel=5.14.0-570.42.2.1.dug.el9 2>&1 | tee ~/vastnfs-4.5.13-build.log

[adm_irfant@pbld0001 buildbarn]$ cd /localData/adm_irfant/buildbarn/packages/el9/vastnfs/4.5.13/distgit
[adm_irfant@pbld0001 distgit]$ git add vastnfs.spec sources .gitignore
[adm_irfant@pbld0001 distgit]$ git commit -m "IT-7934 build for vastnfs 4.5.13"
[adm_irfant@pbld0001 distgit]$ git push
[adm_irfant@pbld0001 distgit]$ rpkg tag
Created tag vastnfs-4.5.13-OFED.4.5.1.0.1.1.gb4fdfac.multikernel.vast_6.6.4_100.fc38.x86_64
[adm_irfant@pbld0001 distgit]$ git push --tags

[adm_irfant@pbld0001 distgit]$ cd ../..
[adm_irfant@pbld0001 vastnfs]$ cd /localData/adm_irfant/buildbarn/
[adm_irfant@pbld0001 buildbarn]$ git add packages/el9/vastnfs/4.5.13
[adm_irfant@pbld0001 buildbarn]$ git commit -m "IT-7934 el9: add vastnfs 4.5.13 recipe"
[adm_irfant@pbld0001 buildbarn]$ git push

```