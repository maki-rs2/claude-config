# 新規作品のセットアップ手順

新しい作品を作るたびに、上から順に行う。終わったらこのファイルは消してよい。

## 1. Unity プロジェクトを作る
- Unity Hub で `UnityProjects/<作品名>/` に作る

## 2. テンプレートをコピーする
```bash
cp -R "/Users/tomokazumukai/制作物/UnityProjects/_ProjectTemplate/." "/Users/tomokazumukai/制作物/UnityProjects/<作品名>/"
```

## 3. Git と GitHub
```bash
cd "/Users/tomokazumukai/制作物/UnityProjects/<作品名>"
git init
git lfs install
gh repo create <owner>/<作品名> --private --source . --remote origin
```
- Unity の Project Settings > Editor で、Version Control を Visible Meta Files、Asset Serialization を Force Text にする(新しい Unity ではこれが初期値)
- YAML のマージを使うなら、`.git/config` に UnityYAMLMerge のパスを書く(`git config merge.unityyamlmerge.driver '"<UnityのパスのTools/UnityYAMLMerge>" merge -p %O %B %A %A'`)
- CLAUDE.md の【owner/name】を、作ったリポジトリ名に書き換える
- 最初のコミットと push をする

## 4. Unity 側の準備
- Package Manager で Input System と Test Framework を入れる(Input System は Player Settings の Active Input Handling も切り替える)
- asmdef を作る: `Assets/Scripts/<作品名>.asmdef`(ランタイム)、`Assets/Scripts/Editor/<作品名>.Editor.asmdef`(エディタ専用)、`Assets/Tests/EditMode/`、`Assets/Tests/PlayMode/` にテスト用
- `isuzu-unity-cli verify` が通ることを確かめる。通らなければ、isuzu-unity-cli 側のパッケージや設定がこの作品に入っているかを確かめる

## 5. 確認
- `isuzu-unity-cli verify --test --filter '.*'` が終了コード 0 で終わる
- `git status` に `Library/` などが出てこない
