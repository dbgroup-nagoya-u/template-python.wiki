最低限の開発環境を整えるまでの手順を説明する．
なお，下記の環境を前提とする．

| item | values |
| --- | --- |
| OS | Ubuntu 20.04 LTS |
| 使用エディタ | Visual Studio Code |

## pyenvのインストール

[コンパイルなどに必要なライブラリを手元のOSにインストール](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)する．

```bash
sudo apt-get update; sudo apt-get install make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

[pyenvをインストール](https://github.com/pyenv/pyenv-installer)し，必要な`PATH`などを`~/.bashrc`へ加えシェルを再起動．

```bash
curl https://pyenv.run | bash
cat << 'EOF' >> ${HOME}/.profile

#enable pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
eval "$(pyenv init -)"
EOF
exec $SHELL
```

pyenvでインストール可能なバージョンを確認する．
以下はPython 3系のバージョン一覧を確認するためのコマンド．

```bash
pyenv install --list | grep -E '^\s*3.*'
```

好きなバージョンのPythonをインストールし，通常利用するように設定．

```bash
pyenv install <version>
pyenv global <version>
```

## pipenvのインストール

`pip`自身の更新．

```bash
python -m pip install --upgrade pip
```

[pipenv](https://pipenv-ja.readthedocs.io/ja/translate-ja/index.html)をインストール．

```bash
pip install pipenv
```
