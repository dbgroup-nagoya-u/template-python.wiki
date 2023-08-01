最低限の開発環境を整えるまでの手順を説明する．なお，以下のコマンド例はUbuntu 20.04を前提としているため，他の環境では適宜読み替えること（個人的には，Windowsユーザであれば[WSL](https://docs.microsoft.com/ja-jp/windows/wsl/install)の使用をおすすめする）．

## pyenvのインストール

[コンパイルなどに必要なライブラリを手元のOSにインストール](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)する．

```bash
sudo apt update; sudo apt install build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev curl \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev
```

[pyenvをインストール](https://github.com/pyenv/pyenv-installer)し，必要な`PATH`などを`~/.bashrc`へ加えシェルを再起動．なお，Bashを使用している場合は`~/.profile`が`~/.bashrc`を読み込んでくれるが，他のシェルを使用している場合は適宜`~/.profile`へも書き込むこと．

```bash
curl https://pyenv.run | bash
```

```bash
cat << 'EOF' >> ${HOME}/.bashrc

# enable pyenv
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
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
