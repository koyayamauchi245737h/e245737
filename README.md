# partA
## A1
出力
3 

ゼロでない理由は、クローンした時点で過去の全履歴分のオブジェクト（blob・tree・commit）が .git/objects/ に転送済みだから

## A2

出力
c5269ce116a781ca003cea26f94f214d506d3a6e

ref: refs/heads/kitchen/koyayamauchi245737h


## A3

出力
100644 blob 447bbf8d5bd82a7d18e53590f3af223b361e7f44	README.md

tree オブジェクトには blob が1行だけ並んでいる。

## A4

 ### git log --oneline | tail -1
c5269ce Initial commit
### git checkout  c5269ce
Note: switching to 'c5269ce'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.


