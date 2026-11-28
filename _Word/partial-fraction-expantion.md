---
time: 2026-11-29T02:44
jp: 部分分数展開
en: Partial Fraction Expantion
aliases:
  - "部分分数展開"
  - "PFE"
  - "部分分数分解"
  - "ヘヴィサイドの部分分数展開"
  - "ヘビサイドの部分分数展開"
  - "ヘヴィサイドの展開定理"
  - "カバーアップ法"
  - "Heaviside Cover-Up Method"
  - "Partial Fraction Decomposition"
tags:
  - 分野/数学/解析学
  - 分野/制御工学/古典制御
  - 要素/手法・アルゴリズム
up:
  - "[[_Word/inverse-laplace-transform|逆ラプラス変換]]"
sibling:
  - "[[_Word/laplace-transform|ラプラス変換]]"
  - "[[_Word/residue-theorem|留数定理]]"
pair:
person:
  - "[[_Name/oliver-heaviside|オリヴァー・ヘヴィサイド]]"
source:
  - "https://manabitimes.jp/math/1221"
---
# 部分分数展開（Partial Fraction Expantion, PFE）
> 有理関数を，分母が1次式（またはその累乗）の簡単な分数の和に分解する操作．制御工学では，逆ラプラス変換を行うための前処理として用いる．

ここでは「ヘヴィサイドの方法」のメモを残す．

## ヘヴィサイドのPFE


### 例1
> 最も基本的な形（全て単根）

$$
F(s) = \frac{s+3}{(s+1)(s+2)}
$$

①分解後の形を決める  
　極は $s = -1, -2$ の単根なので...

$$
F(s) = \frac{k_1}{s+1} + \frac{k_2}{s+2}
$$

②係数 $k_1, k_2$ を求める  
　見ている項の分母＊を元の式にかけ，＊を0にするような $s$ の値を代入

$$
\begin{align*}
k_1 &= (s+1)F(s) \bigg|_{s=-1} = \frac{s+3}{s+2} \bigg|_{s=-1} = \frac{2}{1} = 2 \\
k_2 &= (s+2)F(s) \bigg|_{s=-2} = \frac{s+3}{s+1} \bigg|_{s=-2} = \frac{1}{-1} = -1
\end{align*}
$$

③完成  

$$
F(s) = \frac{2}{s+1} - \frac{1}{s+2}
$$

### 例2　2重根
> 分母に $s^2$ を含む場合（微分が必要）

$$
F(s) = \frac{1}{s^2 (s+1)}
$$

①分解後の形を決める
　$s = 0$ が2重根，$s = -1$ が単根なので...  
　（2重根は分数2つになる）
$$
F(s) = \frac{k_1}{s^2} + \frac{k_2}{s} + \frac{k_3}{s+1}
$$

②係数 $k_1, k_2, k_3$ を求める
　★重根の低次には微分が必要  
　★また，微分n回につきnの階乗で割る操作が必要
$$
\begin{align*}
k_1 &= s^2 F(s)\bigg|_{s=0} = \frac{1}{s+1}\bigg|_{s=0} = \frac{1}{0+1} = 1 \\
k_2 &= \frac{1}{1!} \frac{d}{ds} s^2 F(s)\bigg|_{s=0} = \frac{d}{ds} \left( \frac{1}{s+1} \right) \bigg|_{s=0} = - \frac{1}{(s+1)^2}\bigg|_{s=0} = -1\\
k_3 &= (s+1)F(s)\bigg|_{s=-1} = \frac{1}{s^2}\bigg|_{s=-1} = 1
\end{align*}
$$

③完成

$$
F(s) = \frac{1}{s^2} - \frac{1}{s} + \frac{1}{s+1}
$$


### 例3　3重根
> 分母に $s^3$ を含むばあい（2回微分が必要）
> ～↓1次遅れ系に，定加速度入力 ($1/s^3$) を入れたときの応答～

$$
F(s) = \frac{1}{s^3 (s+1)}
$$

①分解後の形を決める

$$
F(s) = \frac{k_1}{s^3} + \frac{k_2}{s^2} + \frac{k_3}{s} + \frac{k_4}{s+1}
$$

②係数 $k_1, \cdots , k_4$ を求める

- $k_1$ 3重根の3次の項なので，(3-3=0) で微分不要
$$
\begin{align*}
k_1 &= s^3 \cdot F(s) \bigg|_{s=0} \\
&= s^3 \cdot \frac{1}{s^3 (s+1)} \bigg|_{s=0} \\
&= 1
\end{align*}
$$

- $k_2$ 3重根の2次の項なので，(3-2=1) その差の「1」回微分と，「1」の階乗で割る操作が必要
$$
\begin{align*}
k_2 &= \frac{1}{1!} \cdot \frac{d}{ds} \left\{ s^3 \cdot F(s) \right\} \Bigg|_{s=0} \\
&= \frac{1}{1!} \cdot \frac{d}{ds} \left\{ s^3 \cdot \frac{1}{s^3 (s+1)} \right\} \Bigg|_{s=0} \\
&= \frac{1}{1!} \cdot \frac{-1}{(s+1)^2} \Bigg|_{s=0} \\
&= \frac{1}{1!} \cdot \frac{-1}{1} \\
&= -1
\end{align*}
$$

- $k_3$ 3重根の1次の項なので，(3-1=2) その差の「2」回微分と，「2」の階乗で割る操作が必要
$$
\begin{align*}
k_3 &= \frac{1}{2!} \cdot \frac{d^2}{ds^2} \left\{ s^3 \cdot F(s) \right\} \Bigg|_{s=0} \\
&= \frac{1}{2!} \cdot \frac{d^2}{ds^2} \left\{ s^3 \cdot \frac{1}{s^3 (s+1)} \right\} \Bigg|_{s=0} \\
&= \frac{1}{2!} \cdot \frac{d}{ds} \left\{ \frac{-1}{(s+1)^2} \right\} \Bigg|_{s=0} \\
&= \frac{1}{2!} \cdot \frac{-\{ (-1) \cdot 2(s+1)  \}}{(s+1)^4} \Bigg|_{s=0} \\
&= \frac{1}{2!} \cdot \frac{2}{(s+1)^3} \Bigg|_{s=0} \\
&= \frac{1}{2!} \cdot \frac{2}{1} \\
&= 1
\end{align*}
$$
- $k_4$
$$
\begin{align*}
k_4 &= (s+1) \cdot F(s) \bigg|_{s=-1} \\
&= (s+1) \cdot \frac{1}{s^3 (s+1)} \bigg|_{s=-1} \\
&= \frac{1}{-1} \\
&= -1
\end{align*}
$$

③完成
$$
F(s) = \frac{1}{s^3} - \frac{1}{s^2} + \frac1{s} - \frac{1}{s+1}
$$

## 制御で使う場面
> 逆ラプラス変換・逆z変換で時間領域に戻す前処理で使う  
> (ラプラス変換・z変換が線形なので使える)  
> PFEは有理関数でないと行えない，時間領域関数には使えない  
> 

|     領域     |                            典型的な形・例                             | PFEを使う機会 |
| :--------: | :------------------------------------------------------------: | :------: |
| t領域<br>k領域 | 指数・三角関数<br>(有理関数でない)<br>$$■e^{-●t}-▲e^{-▼t} \\ \sin \omega t$$ |    ×     |
| s領域<br>z領域 |               有理関数<br>$$\frac{s+▲}{(s+■)(s+●)}$$               |    ○     |

### フローチャート

```mermaid
flowchart TD

A["【s領域】<br> 伝達関数 $$F(s)$$ <br> 積の形式"]
B["【s領域】<br> 伝達関数 $$F(s)$$ <br> 和の形式"]
C["【t領域】<br> 伝達関数 $$f(t)$$"]

A -->|PFE| B
B ==>|逆ラプラス変換| C

D["【z領域】<br> 伝達関数 $$F(z)$$ <br> 積の形式"]
E["【z領域】<br> 伝達関数 $$F(z)$$ <br> 和の形式"]
F["【k領域】<br> 伝達関数 $$f(k)$$"]

D -->|PFE| E
E ==>|逆z変換| F
```

