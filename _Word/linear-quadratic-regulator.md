---
time: 2026-12-14T21:19
jp: 最適レギュレータ
en: Linear Quadratic Regulator
aliases:
  - "最適レギュレータ"
  - "LQR"
  - "LQ制御"
  - "線形2次レギュレータ"
  - "LQ最適制御"
  - "Optimal Regulator"
tags:
  - 分野/制御工学/現代制御
  - 要素/手法・アルゴリズム
up:
  - "[[_Word/optimal-control|最適制御]]"
  - "[[_Word/state-feedback|状態フィードバック]]"
sibling:
  - "[[_Word/pole-placement|極配置法]]"
  - "[[_Word/inverse-linear-quadratic-design|ILQ設計法]]"
  - "[[_Word/linear-quadratic-integral-control|最適サーボ系]]"
pair:
  - "[[_Word/kalman-filter|カルマンフィルタ]]"
person:
  - "[[_Name/rudolf-kalman|ルドルフ・カルマン]]"
source:
  - "https://blog.control-theory.com/entry/lqr-state-feedback"
---
# 最適レギュレータ（Linear Quadratic Regulator, LQR）
> 線形システムに対し，状態の大きさと入力の大きさの重み付き2乗和（2次形式評価関数）を最小にする状態フィードバック則を求める制御系設計法．

## 問題設定
状態方程式 $\boldsymbol{\dot{x}} = \boldsymbol{A}\boldsymbol{x} + \boldsymbol{B}\boldsymbol{u}$ で表される系に対し，次の評価関数 $\boldsymbol{J}$ を最小にする入力 $\boldsymbol{u}$ を求める．

$$
\boldsymbol{J} = \int_0^\infty \left( \boldsymbol{x}^\top \boldsymbol{Q}\boldsymbol{x} + \boldsymbol{u}^\top \boldsymbol{R} \boldsymbol{u} \right) dt
$$

ここで，  
- $\boldsymbol{Q}$：状態に関する重み（半正定）
	- 大きいほど応答が早くなる
- $\boldsymbol{R}$：入力に関する重み（正定）
	- 大きいほど入力が小さく
	- 小さいほど応答は緩やかに  

QとRの比で指定する．  
★比なので，片方を固定してもう片方を「重み」として探索することもある．  
Rを一律でX倍することは，Qを一律で1/X倍することと同じ．

## 解
最適な入力は，状態FBで $\boldsymbol{u} = - \boldsymbol{K}\boldsymbol{x}$ の形となる．  
ゲイン $\boldsymbol{K}$ は  

$$
\boldsymbol{K} = \boldsymbol{R}^{-1}\boldsymbol{B}^\top\boldsymbol{P}
$$

で得られる．  
$\boldsymbol{P}$ は[リカッチ代数方程式](_Word/algebraic-riccati-equation.md)の正定対称解．  

※解が存在するためには，次が必要
- $(\boldsymbol{A}, \boldsymbol{B})$ が可制御

## 特徴
- 設計結果の閉ループ系は必ず安定となる
- 1入力系では次のロバスト性を持つ（全状態を観測できる場合）
	- ゲイン余裕が 無限大
	- 位相余裕が 60°以上
- 全状態を観測できない場合は，[オブザーバ](_Word/observer.md)や[カルマンフィルタ](_Word/kalman-filter.md)で状態を推定して組み合わせることが必要

## 弱点
- Q, Rを選んでも，閉ループの応答がどうなるかは直接分からない
- →所望の応答を得るためには，重みの試行錯誤が必要
- →これの対策：ILQ設計法

## レギュレータとサーボ系
LQRは状態を零に戻す（レギュレート）問題の解．  
目標値に追従させたい場合は，偏差の積分を状態に加えた拡大系にLQRを適用するという「最適サーボ系(LQI)」の形で用いる．

## MATLAB
- コマンド：`lqr`
