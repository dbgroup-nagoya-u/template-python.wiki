最低限の開発環境を整えるまでの手順を説明する．
なお，下記の環境を前提とする．

| item | values |
| --- | --- |
| OS | Ubuntu 20.04 LTS |
| 使用エディタ | Visual Studio Code |

## pyenvのインストール

[コンパイルなどに必要なライブラリを手元のOSにインストール](https://github.com/pyenv/pyenv/wiki/common-build-problems#prerequisites)する．

```bash
sudo apt update
sudo apt install -y build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev libffi-dev liblzma-dev python-openssl python3-pip git
```

[pyenvをインストール](https://github.com/pyenv/pyenv-installer)し，必要な`PATH`などを`~/.bashrc`へ加えシェルを再起動．

```bash
curl https://pyenv.run | bash
cat << 'EOF' >> ${HOME}/.bashrc

#enable pyenv
export PATH="${HOME}/.pyenv/bin:${PATH}"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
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
