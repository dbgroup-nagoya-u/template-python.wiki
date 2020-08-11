## 使用方法

1. [テンプレートを使用してリポジトリを作成する](https://github.com/dbgroup-nagoya-u/template-python/generate)．
1. 作成したリポジトリをcloneした後，下記コマンドを実行し名前変更を行う．なお，<new_project>は自身のリポジトリ名で置き換えること．

```bash
git clone <clone_uri>
cd <new_project>
git mv project_name <new_project>
grep -rl --exclude-dir={.git,.venv} 'project_name' ./ | xargs -n 1 sed -i 's/project\_name/<new_project>/g'
git commit -am "rename project"
```