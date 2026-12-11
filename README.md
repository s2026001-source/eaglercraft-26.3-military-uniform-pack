# Eaglercraft 26.3 軍服・迷彩服リソースパック

Eaglercraft 26.3（Minecraft Java Edition 26.3 ベース / `pack_format: 97`）に対応した、ミリタリー系の軍服・迷彩服リソースパックです。
Zeus Mod（Lua Mod）やコマンドと組み合わせることで、全身の装着見た目とインベントリアイコンの両方を軍服に変更できます。

## 収録されている軍服（全4種類）
* **ジャングル・草原迷彩**（`minecraft:camo_jungle`）
* **雪原迷彩**（`minecraft:camo_snow`）
* **砂漠迷彩**（`minecraft:camo_desert`）
* **特殊部隊・SWAT装備**（`minecraft:swat`）

---

## 導入方法
1. 画面右側の **[Releases]**（リリース）を開き、最新の **`MilitaryUniforms-26.3.zip`** をダウンロードします（※`Source code` ではなく一番上の `.zip` を選んでください）。
2. Eaglercraft 26.3 を起動し、**「設定 (Options)」→「リソースパック (Resource Packs)」** を開きます。
3. ダウンロードした `MilitaryUniforms-26.3.zip` を画面にドラッグ＆ドロップ（または選択）し、右側（選択中）に移動させて「完了」を押します。

---

## ゲーム内での呼び出し方（テスト用コマンド例）
チャット欄で以下のコマンドを実行すると、装着見た目とインベントリアイコンが適用された装備を入手できます（`swat` の部分を `camo_jungle` / `camo_snow` / `camo_desert` に変えると他の迷彩になります）。

* **ヘルメット：**
  `/give @s minecraft:iron_helmet[minecraft:equippable={slot:"head",asset_id:"minecraft:swat"},minecraft:item_model="minecraft:swat_helmet"]`
* **チェストプレート（上着）：**
  `/give @s minecraft:iron_chestplate[minecraft:equippable={slot:"chest",asset_id:"minecraft:swat"},minecraft:item_model="minecraft:swat_chestplate"]`
* **レギンス（ズボン）：**
  `/give @s minecraft:iron_leggings[minecraft:equippable={slot:"legs",asset_id:"minecraft:swat"},minecraft:item_model="minecraft:swat_leggings"]`
* **ブーツ（靴）：**
  `/give @s minecraft:iron_boots[minecraft:equippable={slot:"feet",asset_id:"minecraft:swat"},minecraft:item_model="minecraft:swat_boots"]`

---

## Mod制作者向けアセットID一覧
自作の Zeus Mod（`main.lua`）などでこのリソースパックの見た目を指定する場合は、以下のIDを使用してください。

* **装着モデル（`asset_id`）：** `minecraft:camo_jungle` / `minecraft:camo_snow` / `minecraft:camo_desert` / `minecraft:swat`
* **インベントリアイコン（`item_model`）：** `minecraft:<種類>_helmet` / `_chestplate` / `_leggings` / `_boots`
