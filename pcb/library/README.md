# 独自 KiCad ライブラリ

このプロジェクトで使用している独自シンボル / フットプリントを置くディレクトリです。
`pcb/raygun/`, `pcb/target/`, `pcb/base/` の各プロジェクトから、
プロジェクトローカルのライブラリテーブル（`sym-lib-table` / `fp-lib-table`）経由で
`${KIPRJMOD}/../library/` として参照しています。

## 配置

```text
pcb/library/
├── 00_MyLibrary.kicad_sym            ← シンボルライブラリ（1ファイル）
└── 00_MyFootPrintLibrary.pretty/     ← フットプリントライブラリ（.kicad_mod を格納）
    ├── microbit_holes.kicad_mod
    ├── TB_2P_mini.kicad_mod
    ├── USB-C_power_connector.kicad_mod
    ├── R_Hirizontal.kicad_mod
    └── R_Vertical.kicad_mod
```

このプロジェクトで使用するシンボル / フットプリントのみを収録しています
（元は他プロジェクトと共用のライブラリでしたが、未使用分は削除済みです）。

## 収録内容

### シンボル (`00_MyLibrary`)

| シンボル | 使用基板 |
| --- | --- |
| `microbit_holes` | raygun / target |
| `TB_2P_mini` | raygun / base |
| `USB-C_power_connector` | base |

### フットプリント (`00_MyFootPrintLibrary`)

| フットプリント | 使用基板 | 用途 |
| --- | --- | --- |
| `microbit_holes` | raygun / target | micro:bit リング端子の取付パッド（Ø4mm×5） |
| `TB_2P_mini` | raygun / base | 2P ミニ端子台 |
| `USB-C_power_connector` | base | USB-C 電源コネクタ |
| `R_Hirizontal` | raygun | 抵抗（横置き） |
| `R_Vertical` | raygun | LED（縦置き） |

## KiCad 側の設定について

各プロジェクトディレクトリに `sym-lib-table` / `fp-lib-table` を同梱済みのため、
リポジトリを clone した人は追加設定なしで基板を開けます。

グローバルライブラリ設定に同名（`00_MyLibrary` / `00_MyFootPrintLibrary`）が
登録されている環境では、プロジェクトローカル側が優先されます。
もし KiCad が nickname の重複を警告する場合は、
「設定 → シンボルライブラリ / フットプリントライブラリ」のグローバルタブから
同名エントリを削除してください。
