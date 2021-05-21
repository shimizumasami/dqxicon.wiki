## 開発時のブランチフロー
1. 最新の master ブランチを取得

    ```
    git checkout master
    git pull origin master
    ```
2. 開発用ブランチを作成 (例: issue #2 を対応とする)

    ```
    git checkout -b feature/#2
    ```
3. ブランチにて作業し、適宜コミットする
4. ローカルブランチをリモートにプッシュする

    ```
    git push origin feature/#2
    ```
5. プルリクエスト作成する

    ```
    https://github.com/shimizumasami/dqxicon/compare
    base: master
    compare: feature/#2
    ```