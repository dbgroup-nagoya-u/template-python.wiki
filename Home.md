## 使用方法

1. [Pythonの開発環境を整える](https://github.com/dbgroup-nagoya-u/template-python/wiki/Python%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)．
1. [テンプレートを使用してリポジトリを作成する](https://github.com/dbgroup-nagoya-u/template-python/generate)．
1. 作成したリポジトリをcloneした後，下記コマンドを実行し名前変更を行う．なお，<repository_name>および<your_package>は適宜自身のリポジトリ名などで置き換えること．

```bash
git clone <clone_uri>
cd <repository_name>
git mv package_name <your_package>
grep -rl --exclude-dir={.git,.venv,__pycache__} 'package_name' ./ | xargs -n 1 sed -i 's/package\_name/<your_package>/g'
sed -i 's/template-python/<repository_name>/g' README.md
git commit -am "rename project"
```

## 推奨開発環境

開発に関しては[Visual Studio Code](https://code.visualstudio.com/)の使用を想定する．また，以下の拡張を使用する．

- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance)
- [Python Docstring Generator](https://marketplace.visualstudio.com/items?itemName=njpwerner.autodocstring)
- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)

なお，VS Codeで初めてリポジトリを開いた際はコマンドで`> Python: Select Interpreter`と入力し，対応する仮想環境内の`python`を指定すること．2回目以降は選択したインタプリタが優先して使用されるため，この操作は必要ない．

## CI

GitHub Actions用の設定をリポジトリに含んでいるため，`main`ブランチへのpushないしpull requestを行うたびに以下の処理がCIとして回る．

- [black](https://github.com/psf/black)によるコードの整形及び[flake8](https://flake8.pycqa.org/en/latest/)によるコードチェック．
    - blackによるコード整形によって修正が加えられた場合，その結果は自動でコミットされるため注意．
- `test`ディレクトリ以下に配置された単体テストの実行．
