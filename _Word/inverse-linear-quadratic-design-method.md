---
time: 2026-12-14T21:42
jp: ILQ設計法
en: Inverse Linear Quadratic Design Method
aliases:
  - "ILQ設計法"
  - "ILQ"
  - "ILQ法"
  - "ILQ最適サーボ系設計法"
  - "逆LQ設計法"
  - "Inverse LQ Method"
tags:
  - 分野/制御工学/現代制御
  - 要素/手法・アルゴリズム
up:
  - "[[_Word/linear-quadratic-regulator|最適レギュレータ]]"
  - "[[_Word/optimal-control|最適制御]]"
sibling:
  - "[[_Word/linear-quadratic-integral-control|最適サーボ系]]"
  - "[[_Word/pole-placement|極配置法]]"
pair:
person:
  - "[[_Name/takao-fujii|藤井 隆雄]]"
source:
  - "https://www.jstage.jst.go.jp/article/sicetr1965/32/4/32_4_539/_article/-char/ja/"
---
# ILQ設計法（Inverse Linear Quadratic Design Method, ILQ）
> 最適レギュレータの逆問題の結果に基づき，設計者が指定した目標値応答を満たしつつ，最適性も保証する最適サーボ系の設計法．

## 「逆問題」について
通常の [LQR](_Word/linear-quadratic-regulator.md)（順問題）は，重み Q, R を与えてFBゲイン K を求める．  
ILQ では向きが逆（逆問題）である．  

「あるゲイン K が与えられたとき，それが何らかの Q, R に対して最適になっているか」を問う．  
ILQ 設計法では，この結果を利用し，先に応答の仕様からゲインを求め，あとから最適性を保証するという順序をとる．

## 設計の流れ
1. 目標値から出力までの閉ループ伝達関数を指定する
	- MIMO系でも，出力ごとに指定可能
	- (↑各出力の応答の時定数を指定するなど)
2. 1. の仕様を漸近的に満たす制御則（ノミナルゲイン）を求める
	- 極配置法と漸近的モデルマッチング
3. 最適性を保証するための調整パラメータを算出する

## 特徴
- [LQR](_Word/linear-quadratic-regulator.md) の弱点（重みと応答の関係が分からない問題）を回避できる
- 応答を直接指定できる
- 制御ゲインが制御対象のパラメータの陽な関数（簡単な式）で表される
- →推定機構と組み合わせれば，パラメータが変動しても指定した応答が得られるようにゲインを変えられる
- 最適性が保証される（[LQR](_Word/linear-quadratic-regulator.md) と同様のロバスト性の性質を引き継ぐ）

## メモ
- ILQ設計法は，大阪大学の藤井隆雄らが提案した日本初の設計法