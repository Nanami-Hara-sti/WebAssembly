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
├── backend/           # WebAssembly バックエンドアプリケーション
│   ├── app/
│   │   ├── app.py     # Python アプリケーションコード
│   │   └── spin.toml  # Spin 設定ファイル
│   └── requirements.txt
├── frontend/          # フロントエンドアプリケーション
├── compose.yml        # Docker Compose 設定（比較用）
└── README.md
```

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

## 実行方法

### バックエンド (Spin)

```bash
cd backend/app
spin build
spin up
```

アプリケーションが `http://localhost:3000` で起動します。

## 開発

### ファイル変更の監視

```bash
cd backend/app
spin watch
```

Pythonファイルやrequirements.txtの変更を検知して自動的にリビルドします。

## Docker との比較

| 項目 | Docker | WebAssembly (Spin) |
|------|--------|-------------------|
| 起動時間 | 秒単位 | ミリ秒単位 |
| メモリ使用量 | MB〜GB | KB〜MB |
| イメージサイズ | 数百MB〜数GB | 数MB |
| セキュリティ | コンテナ分離 | Wasmサンドボックス |

## ライセンス

MIT

## 参考リンク

- [Fermyon Spin](https://developer.fermyon.com/spin)
- [WebAssembly](https://webassembly.org/)
- [WASI](https://wasi.dev/)
