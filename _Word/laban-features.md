---
time: 2026-12-16T01:01
jp: ラバン特徴量
en: Laban Features
aliases:
  - "ラバン特徴量"
  - "ラバン特徴"
  - "Laban Movement Features"
  - "Laban Effort-Shape Features"
tags:
  - 分野/心理学
  - 分野/情報工学
  - 要素/指標
up:
  - "[[_Word/laban-movement-analysis|ラバン動作解析]]"
sibling:
  - "[[_Word/russells-circumplex-model|ラッセルの円環モデル]]"
pair:
person:
  - "[[_Name/rudolf-von-laban|ルドルフ・フォン・ラバン]]"
  - "[[_Name/toru-nakata|中田 亨]]"
source:
  - "https://staff.aist.go.jp/toru-nakata/Laban.pdf"
---
# ラバン特徴量（Laban Features）
> 舞踊理論家ラバンの身体動作分析（ラバン動作解析）の概念を，計測データから計算できる数値として定量化した，身体動作の特徴量．

## 元になった理論：ラバン動作解析
ラバンは，身体動作を記述する方法として  
- ①「Effort-Shape Description」
- ②「Structural Description」
- ③「Motif Description」  
の3つを考案した．この中でラバン特徴量と最も関連があるものは①．  

本来は，舞踊を人が観察して記述するための定性的な枠組み．  
工学分野では，これをカメラ画像やモーションキャプチャにおける数値計算に応用され，ヒューマノイド型ロボットの動作研究のために用いられる．  

## ロボット工学の応用例
ラバン特徴量の定義の例）↓  
- Space：両手2点，頭部1点の3点がなす3角形の面積
- Weight：頭部の上下位置
- Time：両手や頭部の速さ  

ラバン特徴量の定義の仕方は，統一されていない．  

### 用途
> 例）身体動作からの感情分析

```mermaid
flowchart TD

A["人やロボット<br>の動作"]
B["ラバン特徴量"]
C["感情モデル等*"]

A <--> B
B <--> C
```

## Effort
> 動きの背後にある内的な意図や勢い  

例）怒って，「殴る動作」と「グラスに手を伸ばす動作」という2つの動作について．  
いずれも腕を伸ばすという体の使い方はほぼ同じだが，力の強さや制御の仕方，タイミングが大きく異なる．  

Effortではこの違いを次の4つの要素で表現する．

| Effortの要素 | 意味          | 戦闘形態        | 陶酔形態           |
| --------- | ----------- | ----------- | -------------- |
| Space     | 動作の方向の方より   | Direct（直接的） | Indirect（間接的）  |
| Weight    | 動作の力強さ      | Strong（強い）  | Light（軽い）      |
| Time      | 動作の変化と慌ただしさ | Sudden（急な）  | Sustained（持続的） |
| Flow      | 動作の流れの制御    | Bound（抑制的）  | Free（自由）       |

## Shape
> 動作中に体の形がどう変化するかを表す

体を第3者視点から見たときの物理的な広がりを表す．  
3つの平面に分けて捉える方法が主流．
- Door面：上下・左右
- Table面：前後・左右
- Wheel面：前後・上下