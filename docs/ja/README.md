# FES PML Library Documentation

## はじめに

### 動作要件

このPMLライブラリの使用には、**AVEVA E3D Design 3.1.10 以降 / 4.3.0 (UE 4.0.0) 以降**を推奨します。

### インストール

PMLライブラリをセットアップするには、以下の手順に従ってください。

1. [Releases](https://pmlauth.fes-hd.jp/web/releases)ページからPMLライブラリのZIPファイルをダウンロードします。(ログインが必要です)
2. ZIPファイルを任意のディレクトリに展開します。
3. `custom_evars.bat` ファイルをテキストエディタで開きます。
4. `PMLLIB` 環境変数に `pmllib` ディレクトリのパスを追加します。
5. `CAF_UIC_PATH` 環境変数に `cafuic` ディレクトリのパスを追加します。
6. 変更を保存し、**E3D Design**を起動します。

### ライセンス認証

PMLマクロを使用するには、ライセンスが割り当てられている必要があります。詳細については、[FES PMLAuth Server](https://pmlauth.fes-hd.jp/web)ライセンス認証サーバーのページを参照してください。(ログインが必要です)
