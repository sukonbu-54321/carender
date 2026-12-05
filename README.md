# 📅 スケジュールカレンダー (Routine Calendar)

 [!TIP]
> ### 🚀 拡張版「AI Life-OS」のご案内
> 本アプリの学習・ナレッジ管理をさらに発展させ、**ライフログ・習慣・タスク全体をAIと統合管理できる拡張版として「AI Life-OS」** を展開しています。  
> ノートや目標管理にとどまらず、日々の行動記録・習慣トラッキング・タスク最適化をAIとシームレスに連携させたい方は、ぜひあわせてご覧ください！
>
> - 🌐 **Webアプリ**: https://d1ypxbw5rwfpjl.cloudfront.net/
> - 💻 **GitHubリポジトリ**: https://github.com/sukonbu-54321/AI-Life-os

目標管理・日々のルーティン・タスク進捗をひとつにまとめた、クラウド同期対応のスケジュール＆習慣化カレンダーWebアプリです。

---

## ✨ 主な機能

- **🎯 目標ボード**: 年度・月間・週間ごとの目標を設定し、常に意識しながら行動を管理
- **📅 カレンダー＆タスク管理**: 日別のタスク登録、優先度（高・中・低）や進捗率（0〜100%）、メモの管理
- **🏷️ カテゴリーフィルター & 検索**: 「資格」「スキル」「副業」「投資」などのカテゴリー分類（カスタム追加可能）とキーワード検索
- **⏰ ルーティン＆ストリーク記録**: 平日・休日のルーティン切り替え、リアルタイム時計連動、連続達成日数（🔥ストリーク）の可視化
- **☁️ クラウド同期 & オフライン対応**: Firebase (Authentication / Firestore) と `localStorage` を併用し、複数端末でのデータ同期とオフライン利用の両方に対応

---

## 🛠️ 技術スタック

- **フロントエンド**: HTML5 / CSS3 / Vanilla JavaScript (ES Modules)
- **バックエンド / BaaS**: Firebase Authentication, Cloud Firestore, Firebase Hosting

---

## 🚀 セットアップ・使い方

1. **リポジトリのクローン**
   ```bash
   git clone https://github.com/sukonbu-54321/carender.git
   cd carender
   ```

2. **Firebase 設定ファイルの準備（クラウド同期を使う場合）**
   `public1/public/firebase-config.example.json` をコピーして `public1/public/firebase-config.json` を作成し、ご自身の Firebase プロジェクトの設定値を入力してください。
   *(※設定ファイルがない場合でも、`localStorage` を用いたオフラインモードとして動作します)*

3. **ローカルでの起動**
   `public1/public` ディレクトリを任意のローカルサーバー（VS Code Live Server や `firebase serve` など）で配信してブラウザで開きます。

---

## 🔗 関連アプリ

- 💡 [知識ノートアプリ (ThinkTank)](https://thinktank-54321.web.app/)
- 💰 [家計簿アプリ](https://sukonbu-kakeibo.web.app/)
- 🎒 [勉強管理アプリ (StudyQuest)](https://studyquest-54321.web.app/)
