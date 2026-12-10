# すきログ

舞台・コンサート・映画・本の感想をさくっと記録するノート。オフラインでも使えます。

## 公開のしかた（GitHub Pages）
1. GitHubで新しいリポジトリを作る（例：sukilog）
2. このフォルダの中身をすべてアップロード（Add file → Upload files）
3. Settings → Pages → Branch を「main」「/(root)」にして Save
4. 数分後に出るURL（https://ユーザー名.github.io/sukilog/）をAndroidのChromeで開く
5. 右上のメニュー →「ホーム画面に追加」または「アプリをインストール」

## データについて
- 記録と写真はスマホのブラウザの中（IndexedDB）に保存されます。GitHubには上がりません。
- 設定画面の「バックアップ」で、ときどき書き出しておくと安心です。

## 更新したいとき
index.html などを差し替えたら、sw.js の 1行目近くの `sukilog-v1` を `v2` のように変えてアップロードすると、次に開いたとき新しい版になります。
