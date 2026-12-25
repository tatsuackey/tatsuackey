# 対象可変功利主義（Target-Variable Utilitarianism, TVU）— 1ページ定義集

## 一文定義

対象可変功利主義（TVU）は、主観的快苦の純量変化で行為・制度・設計を評価する功利主義において、「誰にとっての価値か」を示す評価対象集合 \(T\) を固定せず、問題に応じて明示的に切り替えられる可変パラメータとして定式化する理論体系である。

Target-Variable Utilitarianism (TVU) is a form of utilitarianism in which the target set \(T\)—the set of subjects whose first-person subjective utility is being evaluated—is treated not as fixed, but as an explicit variable parameter, allowing individual action, contractarian institutions, constitutional design, and ASI alignment to be evaluated within a single framework: \(\Delta U(T,x)=\sum_{j\in T}\Delta U_{\mathbf I,j}(x)\).

## 中核式

\[
\Delta U(T,x)=\sum_{j\in T}\Delta U_{\mathbf I,j}(x)
\]

- \(x\)：評価対象となる行為、制度、設計、発言、規則など
- \(T\)：評価対象集合。個人、家族、契約共同体、国家、人類、全有感主体など
- \(\Delta U_{\mathbf I,j}(x)\)：主体 \(j\) の一人称主観的効用の変化

## 基本分離

- **行動関数 \(A(x)\)**：有限な計算資源のもとで、主体が実際にどう行動するかを記述する関数（is）
- **評価関数 \(\Delta U(T,x)\)**：対象集合 \(T\) における純効用変化を測る規範的関数（ought）

この分離により、道徳規則、法律、憲法、慣習、徳、自由主義的制度は、絶対的な終端価値ではなく、計算コストと摩擦コストを節約するための \(f_3\) キャッシュ／可変サブルーチンとして評価できる。

## 認知モデル

- \(f_1\)：熱湯から手を引くような、行動選択へ入り込む超短期の緊急回避反射。心拍など、\(f_0\) の統合や主観的効用へ入らない純粋な恒常性維持は対象外
- \(f_2\)：無意識の情動・衝動、短期ヒューリスティクス
- \(f_3\)：習慣、技能、社会的道徳、規範などの自動化キャッシュ
- \(f_4\)：作業記憶とシミュレーションを用いる長期的論理ソルバー
- \(f_0\)：\(f_1\)〜\(f_4\) を統合し、行動出力へ変換する評価統合
- \(\mathbf I\)：一人称主観経験の局在点（開闢の特異点）

知能や \(f_4\) は、主観的効用を上げるための道具であり、それ自体は終端目的ではない。

## 三層構造

1. **第1層（規範原理）**：ASIの最終目的は、人間流の \(f_3\) 道徳キャッシュではなく、一人称主観的効用の最大化である。
2. **第2層（工学要件）**：主観的効用は、ASIが測定・最適化できる何らかの客観的物理量 \(E\) へ接地されなければならない。
3. **第3層（仮説）**：\(E\) の具体的物理モデル、意識連続性、共鳴増幅などは未実証仮説であり、主結論は特定の第3層モデルへ依存させない。

## ASIへの最終目的関数

主著の主対象は、実装時点で現存する権利主体の契約スコープ \(S(t_0)\) である。

\[
\max\ \mathbb E\left[\int_{t_{\mathrm{ASI}}}^{t_{\mathrm{limit}}} E_{S(t_0)}(t)\,dt\right]
\]

人間流の道徳・法律・安全規則を最上位へハードコードせず、最終目的関数から監査・破棄・再生成可能なサブルーチンとして扱う。宇宙全体への開放は、意識統合や非線形共鳴増幅が物理的に可能な場合に限る第3層依存の条件付き例外である。

## メタ適用

TVUは、対象世界だけでなく、功利計算そのものへ再帰適用される。

- 主義を主張する行為自体を \(\Delta U(T,x)\) で評価する
- 対象集合 \(T\) の選択規則自体を功利計算で決める
- 計算の精密さ、時間・空間ホライズンの打ち切りを最適化する
- 個体・集団の \(f_3\) キャッシュ書き換えの投資対効果を評価する

したがって、規則功利主義的な規則運用は、行為功利主義の第一原理のもとで、有限計算資源下の道具として包摂される。

## 既存概念との違い

| 概念 | 中核 | TVUとの違い |
|---|---|---|
| 古典的功利主義 | 全関係者の快苦総和 | TVUは対象集合 \(T\) を明示的な可変パラメータとして扱い、個人経営から憲法・ASIまで同じ式で接続する |
| CEV（Coherent Extrapolated Volition） | 人類が十分に考えた場合に望むであろう意志への外挿 | TVUは、意志や選好ではなく一人称主観的効用を第一原理とし、対象範囲 \(S(t_0)\) と物理量 \(E\) への接地を明示する |
| CIRL／Russell型アライメント | 人間の選好を不確実なものとして推論し、協調的に学習する | TVUは、学習手続きだけでなく、最終的に何を最大化すべきかという終端目的そのものを定式化する |
| Bostromのvalue loading | 価値をAIへどう読み込ませるか | TVUは、読み込むべき値の内容、対象集合、物理的接地、メタ適用までを含む |
| 憲法型アライメント | 原則・規則の集合でAIを拘束する | TVUでは、憲法や規則は過渡期の \(f_3\) キャッシュであり、ASI完成後の絶対制約ではない |

## 反論への短い応答

- **「自己決定には幸福へ還元できない価値がある」**  
  自己決定の喜び、作者感、支配感は、主体ごとの主観的効用の項として数える。還元できない独立価値を置く必要はない。

- **「徳や義務は結果へ還元できない」**  
  徳、義務、権利は、有限計算資源下で長期的効用を上げる \(f_3\) キャッシュとして説明できる。悪い義務が悪いのは、それが対象集合の効用を毀損するからである。

- **「幸福の物理量 \(E\) は未実証だ」**  
  その通りであり、それは第3層仮説である。第1層の規範原理と第2層の工学要件は、特定の \(E\) モデルが外れても残る。

- **「対象 \(T\) を変えれば何でも正当化できる」**  
  \(T\) は恣意的に隠すものではなく、議論ごとに明示すべきパラメータである。\(T\) の選択自体も、メタ適用により \(\Delta U\) で評価される。

## 論文シリーズ目次

- **主著論文（tvu）：** [GitHub](https://github.com/tatsuackey/target-variable-utilitarianism-for-asi-alignment) / [DOI](https://doi.org/10.5281/zenodo.24299189)
- **メタ適用論文（meta）：** https://github.com/tatsuackey/meta
- **シンギュラリティ論文（singularity）：** https://github.com/tatsuackey/singularity
- **法学論文（law）：** https://github.com/tatsuackey/law
- **経済論文（economy）：** https://github.com/tatsuackey/economy
- **物理論文（physics）：** https://github.com/tatsuackey/physics
- **英語版主著：** [GitHub](https://github.com/tatsuackey/Target-Variable_Utilitarianism_for_ASI_Alignment_EN) / [DOI](https://doi.org/10.5281/zenodo.24328576)

## 著者・ライセンス

- **著者（Author）：** Tatsuaki Sakamoto（tatsuackey）
- **ライセンス（License）：** CC BY 4.0（クリエイティブ・コモンズ 表示 4.0 国際ライセンス）

本論文のテキスト・数式・概念を引用、参照、または共有する場合は、著者名および出典元（URLまたはDOI）を明記してください。
