# KCES2補助パネル

衣装やアクセサリを一覧から選び、アイテム名と説明を確認できます。

[![最新版](https://img.shields.io/github/v/release/aqbdegozai/KCES2-Helper-Panel.svg?label=Latest)](https://github.com/aqbdegozai/KCES2-Helper-Panel/releases/latest) [![累計DL](https://img.shields.io/github/downloads/aqbdegozai/KCES2-Helper-Panel/total.svg?label=%E7%B4%AF%E8%A8%88DL&color=007ec6)](https://github.com/aqbdegozai/KCES2-Helper-Panel/releases)

**必要な環境・ファイル**　KCES2 と各導入先の BepInEx。COM3D2.5・CRC3D3 との連携は任意です。

[![最新版をダウンロード](https://img.shields.io/badge/最新版をダウンロード-238636?style=for-the-badge)](https://github.com/aqbdegozai/KCES2-Helper-Panel/releases/latest)　[更新履歴](https://github.com/aqbdegozai/KCES2-Helper-Panel/releases)

## 導入方法

配布ページの **Assets** から `KCES2-Helper-Panel-…zip` をダウンロードしてください。

1. ZIP を展開し、`Install.cmd` を開きます。
2. 連携するゲームにチェックを入れます。COM3D2.5 と CRC3D3 の両方を選べます。KCES2 単体なら未選択で進みます。
3. KCES2 と選んだゲームの実行ファイルがあるフォルダーを指定します。

KCES2 には補助パネルと起動フック、COM3D2.5 には起動補助と KCES2 のパスを設定します。CRC3D3 には起動補助を配置し、ゲーム側の公式連携先を使います。

## 操作方法

**F7** でパネルを開閉します。最小化後も F7 で復元できます。次回起動時は非表示で、呼び出すと前回の位置・大きさ・設定を復元します。

- ボディ・服装・アクセサリ・セットのカテゴリボタンは、衣装や公式メニューの表示が変わっても維持されます。
- 着衣・下着・脱衣を切り替えられます。画面を開くと公式の表示設定を適用します。
- 服装・アクセサリは各タブで一括取り外しができます。パーツにマウスを重ねると名前と説明が表示されます。
- 髪はヘアカット対応・一部色変え対応・その他で絞り込み、同じボタンで解除します。
- 上部バーで 100％・75％・50％ に切り替えられます。「設定」で背景の不透明度、カラー選択、ロゴスキップを変更できます。
- ロゴスキップは次回の CRE 単体起動から女性編集へ直行します。Shift を押しながら起動すると、その回だけ通常起動になります。
- アイテム選択、色編集、Undo は公式の操作を使います。ヘアメイク終了前に必要な編集を保存し、公式の確認ダイアログで終了してください。

## アンインストール

ゲームを終了し、導入した環境の該当フォルダーを削除します。

- KCES2 — `BepInEx/plugins/CREditUiNext`
- COM3D2.5 — `BepInEx/plugins/CREditBridgeBootstrap`
- CRC3D3 — `BepInEx/plugins/CRC3D3KcesBootstrap`

[KISS 公式の各製品規約と MOD 利用規約](https://www.kisskiss.tv/kiss/support.html)を確認し、従ってください。

---

[aqbdegozai のプラグイン一覧](https://github.com/aqbdegozai/COM3D2_5_StudioAssist/blob/main/PLUGINS.md)
