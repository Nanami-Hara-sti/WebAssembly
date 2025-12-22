# WebAssembly (Spin) で作る『脱Docker』な超軽量Webアプリ

## 概要

このリポジトリは、WebAssembly (Wasm) と Fermyon Spin を使用して、従来のDockerコンテナよりも軽量で高速なWebアプリケーションを構築することを目的としています。

## なぜ WebAssembly (Spin) なのか？

- **超高速起動**: コールドスタートがミリ秒単位
- **軽量**: Dockerコンテナと比べてメモリ使用量が大幅に削減
- **セキュア**: サンドボックス化された実行環境
- **ポータブル**: WASI標準により、どこでも実行可能

## プロジェクト構成

```
.
├── backend/           
│   └── app/
│       ├── app.py          # Python アプリコード
│       ├── spin.toml       # Spin 設定ファイル
│       └── requirements.txt
├── frontend/          
└── README.md
```

**重要**: Dockerfileは不要！`spin.toml` だけでアプリが動きます。

## 必要な環境

- [Spin CLI](https://developer.fermyon.com/spin/install)
- Python 3.10+
- [componentize-py](https://github.com/bytecodealliance/componentize-py)

## セットアップ

### Spin のインストール

```bash
curl -fsSL https://developer.fermyon.com/downloads/install.sh | bash
```

### componentize-py のインストール

```bash
pip install componentize-py
```

## クイックスタート

たった3行でアプリが起動！Dockerfileは不要です。

```bash
cd backend/app
pip install -r requirements.txt  # 初回のみ
spin up --build
```

アプリケーションが `http://localhost:3000` で起動します。

ブラウザまたはcurlでアクセス：
```bash
curl http://localhost:3000
# => Hello from Python!
```

## 開発

### ファイル変更の監視

```bash
cd backend/app
spin watch
```

Pythonファイルやrequirements.txtの変更を検知して自動的にリビルドします。

## Docker との比較

### 従来の方法 (Docker)
- `Dockerfile` を書く（20-30行）
- `docker build` でイメージをビルド（数分）
- `docker run` で起動（秒単位）
- イメージサイズ: 数百MB〜数GB

### Spin の方法
- `spin.toml` だけ（10行程度）
- `spin up --build` だけで起動（秒単位）
- バイナリサイズ: 数MB

| 項目 | Docker | WebAssembly (Spin) |
|------|--------|-------------------|
| 設定ファイル | Dockerfile (複雑) | spin.toml (シンプル) |
| 起動時間 | 秒単位 | ミリ秒単位 |
| メモリ使用量 | MB〜GB | KB〜MB |
| イメージサイズ | 数百MB〜数GB | 数MB |
| セキュリティ | コンテナ分離 | Wasmサンドボックス |

### Docker関連ファイル（参考用）
プロジェクトには `.docker-reference` という拡張子のファイルがあります。これらは従来のDocker方式との比較用に残してあります。

## ライセンス

MIT

## 参考リンク

- [Fermyon Spin](https://developer.fermyon.com/spin)
- [WebAssembly](https://webassembly.org/)
- [WASI](https://wasi.dev/)
