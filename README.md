# partA
## Task2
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

### cat .git/HEAD
c5269ce116a781ca003cea26f94f214d506d3a6e

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.


### git checkout -b rescue && git checkout kitchen/koyayamauchi245737h && git branch -d rescue
Switched to a new branch 'rescue'
Switched to branch 'kitchen/koyayamauchi245737h'
Deleted branch rescue (was c5269ce).

## Task3
echo "1. Curry: rice + roux" >> recipes.txt && git add . && git commit -m "feat: add curry recipe"
[kitchen/koyayamauchi245737h 6e77d03] feat: add curry recipe
 1 file changed, 1 insertion(+)
 create mode 100644 recipes.txt

 echo "2. Miso soup: dashi + miso" >> recipes.txt && git add . && git commit -m "feat: add miso soup recipe"
[kitchen/koyayamauchi245737h d20e57c] feat: add miso soup recipe
 1 file changed, 1 insertion(+)

echo "3. Omelette: eggs + butter" >> recipes.txt && git add . && git commit -m "feat: add omelette recipe"
[kitchen/koyayamauchi245737h ae3bee0] feat: add omelette recipe
 1 file changed, 1 insertion(+)

## Task4
 echo "Extra garlic in curry" >> recipes.txt && git add . && git commit -m "aaa"
[kitchen/koyayamauchi245737h 7152e4e] aaa
 1 file changed, 1 insertion(+)

echo "More salt" >> recipes.txt && git add . && git commit -m "fix"
[kitchen/koyayamauchi245737h 59069f8] fix
 1 file changed, 1 insertion(+)

echo "Actually less salt" >> recipes.txt && git add . && git commit -m "oops"
[kitchen/koyayamauchi245737h 9fa737e] oops
 1 file changed, 1 insertion(+)

echo "Perfect seasoning" >> recipes.txt && git add . && git commit -m "final2"
[kitchen/koyayamauchi245737h ae0111d] final2
 1 file changed, 1 insertion(+)

# partB
## 統合前
git log --oneline -6
ae0111d (HEAD -> kitchen/koyayamauchi245737h) final2
9fa737e oops
59069f8 fix
7152e4e aaa
ae3bee0 feat: add omelette recipe
d20e57c feat: add miso soup recipe

## 統合後
git log --oneline -4
5718ce8 (HEAD -> kitchen/koyayamauchi245737h) feat: improve curry recipe
ae3bee0 feat: add omelette recipe
d20e57c feat: add miso soup recipe
6e77d03 feat: add curry recipe

# PartC
### cat recipes.txt
<<<<<<< HEAD
1. Curry: rice + roux(MILD)
=======
1. Curry: rice + roux(EXTRA SPICY)
>>>>>>> spicy-version
2. Miso soup: dashi + miso
3. Omelette: eggs + butter
Extra garlic in curry
More salt
Actually less salt
Perfect seasoning

### git log --oneline --graph -6
*   960c273 (HEAD -> kitchen/koyayamauchi245737h) Merge branch 'spicy-version' into kitchen/koyayamauchi245737h
|\  
| * e13e607 (spicy-version) feat:spicy
* | c1695d8 feat: make curry MILD
|/  
* 5718ce8 feat: improve curry recipe
* ae3bee0 feat: add omelette recipe
* d20e57c feat: add miso soup recipe

# PartD
4f98abb (HEAD -> dessert) feat: add chocolate cake recipe
5c42d3f (HEAD -> kitchen/koyayamauchi245737h) feat: add chocolate cake recipe
cherry-pick は元のコミットを新しい親の上にコピーして作り直すため、親コミットが異なりSHAが変わる。








