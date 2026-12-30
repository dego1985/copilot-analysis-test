# GitHub Copilot Agent Instructions

このファイルはこのリポジトリのすべての Copilot チャットで自動的に読まれます。
こここに記載される内容は、新しいチャットでも自動参照されます。

---

## 📊 GitHub Actions 自動分析ワークフロー

### ✅ 目的
Issue 作成時に GitHub Actions が自動的にデータを分析し、結果をコメント投稿する仕組み

### 🏗️ 構成
- **トリガー**: Issue 作成時に `auto-analyze.yml` が自動実行
- **入力**: `test_data.txt` からデータを読込
- **処理**: Python スクリプトで統計計算
- **出力**: Issue コメントとして分析結果を投稿

### ⏱️ 実行時間
Issue 作成から結果表示まで: **15～30秒**

### 📁 ファイル配置
```
copilot-analysis-test/
├── .github/
│   └── workflows/
│       └── auto-analyze.yml          # ワークフロー定義
├── scripts/
│   └── analyze.py                    # 分析スクリプト
└── test_data.txt                     # 分析対象データ
```

### 🔄 フロー
```
Issue 作成
  ↓ (5～10秒)
GitHub Actions トリガー
  ↓ (3～5秒)
Python スクリプト実行
  ↓ (1～2秒)
コメント自動投稿
  ✅ 完了
```

### 🐛 トラブル対策

**ワークフロー実行されない場合:**
- `.github/workflows/` ディレクトリ存在確認
- YAML 構文エラー確認（GitHub UI の Actions タブで確認可能）
- `test_data.txt` 存在確認

**Python エラーの場合:**
- Python インストール確認: `python --version`
- 必要ライブラリ: `pip install -r requirements.txt`

**コメント投稿されない場合:**
- GitHub Actions の権限設定確認
- `GITHUB_TOKEN` が正しく渡されているか確認

### 📱 使用方法

#### ✨ スマホから Issue 作成
1. GitHub Copilot App で Issue を作成
2. Issue タイトルと説明に分析リクエスト記入
3. 投稿後、数秒で自動分析が実行される
4. コメントで結果を確認

#### 💻 ローカルからの確認
```bash
gh issue view 7 -R dego1985/copilot-analysis-test --json comments
```

### 🚀 次のステップ
- [ ] 複数ファイル対応（CSV/Excel）
- [ ] グラフ画像生成
- [ ] メール通知機能
- [ ] Slack 連携

---

## 🔗 参考リンク

- [Issue #7 - 2024年度売上分析](https://github.com/dego1985/copilot-analysis-test/issues/7)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

**最終更新**: 2026-12-30  
**作成者**: GitHub Copilot
