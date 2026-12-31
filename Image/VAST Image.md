```
[adm_irfant@pbld0001 ~]$ cd /localData/adm_irfant
[adm_irfant@pbld0001 adm_irfant]$ git clone git@github.com:dugeo/buildbarn.git
[adm_irfant@pbld0001 buildbarn]$ cd /localData/adm_irfant/buildbarn/packages/el9/vastnfs
[adm_irfant@pbld0001 vastnfs]$ ls
4.0.34  4.0.35  4.5.1  4.5.10
[adm_irfant@pbld0001 vastnfs]$ mkdir 4.5.13 && cd 4.5.13
[adm_irfant@pbld0001 4.5.13]$ ln -s ../../../../scripts/build-251014.sh build.sh
[adm_irfant@pbld0001 4.5.13]$ cp ../4.0.35/{build.yml,mock.cfg} .

```