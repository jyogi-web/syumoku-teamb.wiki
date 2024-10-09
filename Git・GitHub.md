
# GitHub Desktopの説明書（仮）

必要そうな部分を抜き出してるだけです。わからなかったらこのなんちゃってWikiに頼らず公式のドキュメントをググって学びなさい。

## Clone（リポジトリをクローンする）
クローンを始める前に、GitHub と GitHub Desktop にログインします。

GitHub で、リポジトリのメイン ページに移動します。

ファイルの一覧の上にある  [コード] をクリックします。
![image](https://github.com/user-attachments/assets/3b8683b4-5193-4d7c-a400-5bc0773c1c28)
リポジトリをクローンして GitHub Desktop で開くには、 [GitHub Desktop で開く] をクリックします。
![image](https://github.com/user-attachments/assets/322e6dfc-2fdd-4060-8048-88613f10fa6f)
選択] をクリックし、リポジトリをクローンするローカル ディレクトリへ移動します。

![image](https://github.com/user-attachments/assets/a438eeb2-e161-460e-8b0d-53b3290a0071)

[複製] をクリックします。
## Branch（ブランチの操作）

1. 現在のブランチを確認し、新しいブランチを作成するには、右上の「Current Branch」をクリックします。
   ![image](https://github.com/user-attachments/assets/bd05ec18-c5b1-4617-add2-695cfb761a07)

2. 新しいブランチを作成したい場合は、「New Branch」を選択してブランチ名を入力します。
   ![image](https://github.com/user-attachments/assets/e3205ff5-ff6d-4960-ab22-9f723a5b8377)

3. 作成したブランチに切り替わった状態で作業が可能です。不要なブランチを削除したい場合は「Delete Branch」を使います。
   ![image](https://github.com/user-attachments/assets/d090fefd-b400-4790-99df-a17efbe8c996)

## Add&Commit&Push（変更をリモートリポジトリにプッシュする）
左側のサイドバーにある [変更] タブで次の手順を実行します。

赤い  アイコンは、削除されたファイルを示します。

黄色の  アイコンは、変更されたファイルを示します。

緑の  アイコンは、追加されたファイルを示します。
   ![image](https://github.com/user-attachments/assets/1430bc5e-ebb4-4c3e-b1d7-8f28b05dca14)

変更のリストの下のSummary（サマリー）フィールドに短く分かりやすいコミットメッセージを入力してください。 Description（説明）フィールドに、変更に関するさらに詳しい情報を追加することもできます。

   ![image](https://github.com/user-attachments/assets/2022876f-6950-4e45-a98d-4efd673263bc)

[説明] フィールドの下にある [<ブランチ> にコミット] をクリックします。

コミットしようとしているブランチが保護されている場合、Desktopは警告します。

変更を移動するには、 [switch branches](https://docs.github.com/ja/desktop/making-changes-in-a-branch/%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88) をクリックします。
保護されたブランチに変更をコミットするには、 [<ブランチ名> にコミット] をクリックします。
保護されたブランチの詳細については、「[保護されたブランチについて](https://docs.github.com/ja/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)」を参照してください。

ローカルの変更をリモート リポジトリにプッシュするには、リポジトリ バーの [Push origin] (オリジンへプッシュ) をクリックします。
   ![image](https://github.com/user-attachments/assets/8ced4544-3b0b-4e17-82a3-16fdf8336bab)

# 参考

- [GitHub Desktop公式ドキュメント - コミットと変更の確認](https://docs.github.com/ja/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop)
- [GitHub Desktop公式ドキュメント - リポジトリのクローン](https://docs.github.com/ja/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop)
- [GitHub Desktop公式ドキュメント - ブランチの管理](https://docs.github.com/ja/desktop/making-changes-in-a-branch/managing-branches-in-github-desktop)
