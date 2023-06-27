# githubについて
バージョン管理をしやすくするツール
全然わからないので間違ってたら修正および加筆ください

基本的な機能
* `code:gitbash`
* `git init ///curent directryをgitでバージョン管理を始める`
* `git remote add origin ~    //リモートリポジトリを登録`
* `git checkout -d ~    //ブランチを作成して作成したブランチに移動する`
*  `git add .		//現在のブランチのファイルの変更を記録`
*  `git commit		//addされた変更からコミットを作成`
*  `git push origin ~ //コミットをリモートリポジトリの～ブランチにプッシュ`
*  `git pull origin ~ //リモートリポジトリの～ブランチの内容を取ってきて(fetch)ローカルの～ブランチにマージする`

# PullRequest
マージする前にコードのレビューをしてもらう機能　いろいろできる

# 作業の流れ
1. developブランチの最新版をPull
2. 作業用のローカルブランチにcheckoutして作業
3. 作業をプッシュ　プルリクエストを作成
4. レビューに従って修正　developにmergeしてもらう 
5. 繰り返し
