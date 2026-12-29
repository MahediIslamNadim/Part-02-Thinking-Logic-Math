# Lesson 18: Linear Programming, Convex Optimization ও Simplex — সীমিত বাজেট, সময় ও রিসোর্সে সর্বোচ্চ লাভ বের করার গণিত (Linear Programming & Resource Allocation)

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কীভাবে সীমিত সময়, বাজেট, যন্ত্রপাতি বা জায়গার (Constraints) ভেতরে থেকে **Linear Programming (LP)** ও **Convex Optimization** ব্যবহার করে গাণিতিকভাবে নিশ্চিত **সর্বোচ্চ লাভ বা সর্বনিম্ন খরচ (Global Optimum)** বের করতে হয়, এবং **Shadow Price** দেখে বোঝা যায় কোন রিসোর্স বাড়ালে সবচেয়ে বেশি রিটার্ন আসবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-02-Thinking-Logic-Math` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 3: Engineer -> PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৬০ মিনিট Optimization Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 08: Vectors ও Matrices](../08-linear-algebra-and-vectors/lesson-08-vectors-matrices-and-coordinates-the-language-of-3d-and-ai.md), [Lesson 12: Graph Theory ও Optimization](../12-graph-theory-networks-and-optimization/lesson-12-graph-theory-networks-and-optimization.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-05-Game-Theory-and-World`, `Part-12-Programming-and-Algorithms`, `Part-15-AI-Math-and-Deep-Learning` |
| **Audio / Visual লিংক** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো তোমার একটি মোবাইল সার্ভিসিং শপ আছে। তোমার হাতে প্রতিদিন কাজ করার সময় মাত্র **৮ ঘণ্টা**, আর পার্টস কেনার ক্যাশ আছে **৳৬,০০০**। একটি ডিসপ্লে বদলাতে লাগে **১ ঘণ্টা** ও **৳১,০০০** পার্টস—লাভ হয় **৳৮০০**। আর একটি মাদারবোর্ড IC রিপেয়ারে লাগে **২ ঘণ্টা** ও **৳৫০০** পার্টস—লাভ হয় **৳১,৫০০**। এখন প্রশ্ন: প্রতিদিন কয়টা ডিসপ্লে আর কয়টা IC রিপেয়ার করলে তোমার লাভ **গাণিতিকভাবে সর্বোচ্চ** হবে? আন্দাজে বেছে নিলে কি তুমি হাজার হাজার টাকা হারাচ্ছ?
* **প্রচলিত ভুল ধারণা (Common Myth):** বেশিরভাগ মানুষ "Greedy Rule" ব্যবহার করে—মানে যেটার প্রতি পিসে লাভ বেশি (IC রিপেয়ার, ৳১,৫০০), শুধু সেটাই করতে থাকে! কিন্তু এতে দেখা যায় ৮ ঘণ্টায় মাত্র ৪টা IC কাজ হয় (লাভ ৳৬,০০০), অথচ তোমার হাতে তখনো ৳৪,০০০ পার্টস বাজেট অলস পড়ে আছে! অন্যদিকে শুধু ডিসপ্লে করলে বাজেট শেষ হয়ে সময় বেঁচে যায়। সঠিক গণিত (Linear Programming) বলে—সর্বোত্তম উত্তর প্রায়ই দুটি কাজের একটি নির্দিষ্ট **মিশ্রণে (Corner Point)** লুকিয়ে থাকে।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো তুমি একটা খালি বাগানে দাঁড়িয়ে আছ, আর চারদিকে কয়েকটি সোজা বেড়া (Constraints) দিয়ে একটা ঘেরা জায়গা (**Feasible Region**) বানানো হয়েছে। তোমার কাজ হলো সেই ঘেরা জায়গার ভেতরে দাঁড়িয়ে সবচেয়ে উঁচু পাহাড়ের ঢালে ওঠা, কিন্তু বেড়ার বাইরে যাওয়া যাবে না। এখন মজার বিষয় হলো—মাটিটা যদি একদম সমান ঢালু হয় (Linear), তবে সবচেয়ে উঁচু বিন্দুটা কখনোই মাঝখানে থাকবে না; সেটা অবশ্যই কোনো না কোনো **কোণায় (Corner / Vertex)** থাকবে! তাই পুরো বাগানের কোটি কোটি বিন্দু না খুঁজে শুধু বেড়ার কোণাগুলো চেক করলেই সবচেয়ে ভালো উত্তর পাওয়া যায়।
* **Mentor / Parent Read-Aloud Script:**
  > "ধরো তোমার কাছে একটা ছোট স্কুলব্যাগ আছে, যেখানে সর্বোচ্চ ৩ কেজি ওজন ধরে। তোমার সামনে বই, পানির বোতল আর খেলনা আছে। তুমি ব্যাগ না ছিঁড়ে সবচেয়ে দরকারি জিনিসগুলো কীভাবে সাজাবে? গণিতের একটা দারুণ কৌশল আছে, যা বলে দেয় সীমিত জায়গা আর সময়ের ভেতর কোন কম্বিনেশনটা সবচেয়ে সেরা!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Decision Variables, Objective Function & Constraints):** যেকোনো বাস্তব রিসোর্স সমস্যার তিনটি অংশ থাকে:
   * **Decision Variables ($x_1, x_2, \dots$):** আমরা কোন সংখ্যাগুলো নিয়ন্ত্রণ করতে পারি (যেমন কয়টা ডিসপ্লে $x$, কয়টা IC রিপেয়ার $y$)।
   * **Objective Function ($Z$):** আমরা কী সর্বোচ্চ (লাভ, উৎপাদন) বা সর্বনিম্ন (খরচ, সময়) করতে চাই—যেমন $Z = 800x + 1500y$।
   * **Constraints:** বাস্তব সীমাবদ্ধতা—যেমন সময় $1x + 2y \le 8$, বাজেট $1000x + 500y \le 6000$, এবং ঋণাত্মক না হওয়া $x \ge 0, y \ge 0$।
2. **মৌলিক নিয়ম ২ (Convexity-র জাদু — Local Optimum = Global Optimum):** প্রতিটি রৈখিক অসমতা ($a_1 x + a_2 y \le b$) একটি সমতলকে দুই ভাগে কাটে। এদের সবার কমন এলাকাটি একটি **Convex Polytope** (কোনো খাঁজকাটা গর্ত নেই)। Convex এলাকায় সবচেয়ে বড় আশীর্বাদ হলো: এখানে কোনো "ভুয়া চূড়া" (Local Trap) নেই! তুমি যেকোনো কোণা থেকে উন্নতির দিকে হাঁটতে থাকলে (**Simplex Method**) অবশ্যই **বিশ্বসেরা সমাধান (Global Optimum)**-এ পৌঁছাবে।
3. **কারণ ও ফলাফল (Cause & Effect — Binding Constraint ও Shadow Price):** অপ্টিমাল সমাধানে যে রিসোর্সটি ১০০% শেষ হয়ে যায় তাকে **Binding Constraint** বলে, আর যা বেঁচে থাকে তাকে **Slack** বলে। কোনো Binding রিসোর্স মাত্র ১ একক বাড়ালে মোট লাভ যতটুকু বাড়ে, তাকে **Shadow Price (Dual Variable)** বলে—এটাই তোমাকে বলে দেয় কোথায় বিনিয়োগ করলে সবচেয়ে বেশি লাভ হবে!

```mermaid
flowchart LR
    A["বাস্তব সমস্যা (বাজেট, সময়, জায়গা)"] --> B["মডেলিং (Variables + Objective + Constraints)"]
    B --> C["Convex Feasible Region (বৈধ সমাধানের ক্ষেত্র)"]
    C --> D["Simplex / Interior-Point Solver (কোণা ধরে উন্নতি)"]
    D --> E["Global Optimum (সর্বোচ্চ লাভ / সর্বনিম্ন খরচ)"]
    E --> F["Shadow Price বিশ্লেষণ (কোন রিসোর্স বাড়ানো উচিত?)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র (Standard Form of Linear Programming ও Strong Duality):**
  ভেক্টর-ম্যাট্রিক্স আকারে যেকোনো Linear Program লেখা যায়:
  $$\max_{\mathbf{x}} \quad \mathbf{c}^T \mathbf{x} \quad \text{subject to} \quad A\mathbf{x} \le \mathbf{b}, \quad \mathbf{x} \ge \mathbf{0}$$
  এর সাথে প্রতিটি Primal সমস্যার একটি **Dual Problem** থাকে (যেখানে $\mathbf{y}$ হলো Shadow Prices):
  $$\min_{\mathbf{y}} \quad \mathbf{b}^T \mathbf{y} \quad \text{subject to} \quad A^T \mathbf{y} \ge \mathbf{c}, \quad \mathbf{y} \ge \mathbf{0}$$
  **Strong Duality Theorem** অনুযায়ী, অপ্টিমাল বিন্দুতে $\mathbf{c}^T \mathbf{x}^* = \mathbf{b}^T \mathbf{y}^*$। অর্থাৎ মোট পণ্যের লাভ = প্রতিটি রিসোর্সের প্রান্তিক মূল্যের (Shadow Price) যোগফল!

### বিভিন্ন Optimization পদ্ধতির তুলনা

| পদ্ধতি | সমস্যার ধরন | সুবিধা | সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- |
| **Linear Programming (Simplex / Interior-Point)** | রৈখিক Objective ও রৈখিক Constraints | ১০০% নিশ্চিত Global Optimum, লাখো ভেরিয়েবলে দ্রুত | শুধু সরলরৈখিক সম্পর্কে কাজ করে |
| **Integer Linear Programming (ILP)** | যখন উত্তর পূর্ণসংখ্যা ($0, 1, 2$) হতেই হবে | শিডিউলিং, ফ্লাইট ক্রু, ফ্যাক্টরি প্ল্যানিংয়ে নিখুঁত | NP-Hard; বড় সমস্যায় ধীর হতে পারে |
| **Convex Optimization (QP / SOCP)** | বাটির মতো Convex বাঁকা ফাংশন | পোর্টফোলিও রিস্ক, রোবট MPC ও SVM-এ অসাধারণ | Non-convex সমস্যার জন্য নয় |
| **Gradient Descent (Non-Convex)** | Deep Learning / Neural Networks | বিলিয়ন প্যারামিটারে স্কেল করে | Local Minima বা Saddle Point-এ আটকাতে পারে |

* **কোড / সিমুলেশন (Pure Python Simplex Solver ও Shadow Price বিশ্লেষণ):**

```python
from typing import List, Tuple

def solve_lp_simplex(c: List[float], A: List[List[float]], b: List[float]) -> Tuple[float, List[float], List[float]]:
    """
    Pure-Python Simplex Solver:
    Maximize c^T x subject to A x <= b, x >= 0 (b >= 0).
    Returns: (max_value, optimal_x, shadow_prices)
    """
    m = len(b)       # Constraints সংখ্যা
    n = len(c)       # Decision Variables সংখ্যা
    # Tableau গঠন: [A | I | b] এবং শেষ সারি [-c | 0 | 0]
    tableau = []
    for i in range(m):
        row = [float(v) for v in A[i]] + [1.0 if j == i else 0.0 for j in range(m)] + [float(b[i])]
        tableau.append(row)
    tableau.append([-float(v) for v in c] + [0.0] * (m + 1))

    basis = list(range(n, n + m))

    while True:
        # Entering variable: শেষ সারির সবচেয়ে ঋণাত্মক কলাম
        obj_row = tableau[-1][:-1]
        min_val = min(obj_row)
        if min_val >= -1e-9:
            break
        col = obj_row.index(min_val)

        # Leaving variable: সর্বনিম্ন ধনাত্মক অনুপাত (Minimum Ratio Test)
        ratios = []
        for i in range(m):
            if tableau[i][col] > 1e-9:
                ratios.append((tableau[i][-1] / tableau[i][col], i))
        if not ratios:
            raise ValueError("Unbounded problem!")
        _, row = min(ratios)
        basis[row] = col

        # Pivot অপারেশন
        pivot = tableau[row][col]
        tableau[row] = [v / pivot for v in tableau[row]]
        for i in range(m + 1):
            if i != row:
                factor = tableau[i][col]
                tableau[i] = [tableau[i][j] - factor * tableau[row][j] for j in range(n + m + 1)]

    x = [0.0] * n
    for i, var_idx in enumerate(basis):
        if var_idx < n:
            x[var_idx] = tableau[i][-1]

    max_profit = tableau[-1][-1]
    shadow_prices = tableau[-1][n:n + m]
    return max_profit, x, shadow_prices

# মোবাইল শপ সমস্যা:
# Maximize Z = 800*x (ডিসপ্লে) + 1500*y (IC রিপেয়ার)
# Constraints:
#   1) সময়: 1*x + 2*y <= 8 ঘণ্টা
#   2) বাজেট: 1000*x + 500*y <= 6000 টাকা
c = [800, 1500]
A = [
    [1, 2],
    [1000, 500],
]
b = [8, 6000]

profit, x_opt, shadow = solve_lp_simplex(c, A, b)
print(f"সর্বোচ্চ দৈনিক লাভ: ৳{profit:,.2f}")
print(f"অপ্টিমাল কাজ: ডিসপ্লে = {x_opt[0]:.2f} টি, IC রিপেয়ার = {x_opt[1]:.2f} টি")
print(f"Shadow Price (১ ঘণ্টা সময় বাড়ালে বাড়তি লাভ): ৳{shadow[0]:,.2f}")
print(f"Shadow Price (৳১,০০০ বাজেট বাড়ালে বাড়তি লাভ): ৳{shadow[1] * 1000:,.2f}")
```

* **যাচাইকৃত আউটপুট:**
  * `সর্বোচ্চ দৈনিক লাভ: ৳6,266.67` (পূর্ণসংখ্যায় ৫টি ডিসপ্লে + ১টি IC করলে ৳৫,৫০০, ৪টি ডিসপ্লে + ২টি IC করলে ৳৬,২০০—যেখানে Greedy শুধু IC করলে ছিল ৳৬,০০০!)
  * `অপ্টিমাল কাজ: ডিসপ্লে = 5.33 টি, IC রিপেয়ার = 1.33 টি`
  * `Shadow Price (১ ঘণ্টা সময় বাড়ালে বাড়তি লাভ): ৳733.33`
  * `Shadow Price (৳১,০০০ বাজেট বাড়ালে বাড়তি লাভ): ৳66.67`
  * **বাস্তব সিদ্ধান্ত:** Shadow Price স্পষ্ট দেখাচ্ছে—আরও ৳১,০০০ ক্যাশ জোগাড় করলে লাভ বাড়ে মাত্র ৳৬৬.৬৭, কিন্তু **একজন সহকারী নিয়ে ১ ঘণ্টা টেকনিশিয়ান সময় বাড়ালে লাভ বাড়ে ৳৭৩৩.৩৩**! এটাই হলো গণিতের আসল শক্তি।

* **Edge Cases ও Failure Modes:**
  1. **Fractional vs Integer Trap:** উপরের LP উত্তর এসেছে `5.33` ডিসপ্লে ও `1.33` IC—কিন্তু বাস্তবে কেউ `0.33`টা মোবাইল রিপেয়ার করতে পারে না! শুধু রাউন্ড করলে অনেক সময় Constraint ভেঙে যায়। তাই বাস্তব প্রোডাকশনে **Mixed-Integer Linear Programming (MILP / Branch-and-Bound)** ব্যবহার করা হয়।
  2. **Infeasible বা Unbounded Model:** যদি দুটি শর্ত পরস্পরবিরোধী হয় (যেমন $x \ge 10$ এবং $x \le 5$), তবে কোনো সমাধান নেই (**Infeasible**)। আর যদি কোনো গুরুত্বপূর্ণ সীমাবদ্ধতা ভুলে বাদ দেওয়া হয়, তবে সলভার অসীম লাভ দেখাবে (**Unbounded**)—যা মডেলের ভুল নির্দেশ করে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | এয়ারলাইন্স (ক্রু ও জ্বালানি খরচ কমাতে), ই-কমার্স ডেলিভারি (রুট অপ্টিমাইজ করতে), এবং কৃষক (জমি, পানি ও সারে সর্বোচ্চ ফসল পেতে) সবাই LP ব্যবহার করে। |
| **Dominant Strategy** | শুধু "প্রতি পিসে লাভ" না দেখে **প্রতি ইউনিট Bottleneck Resource-এ লাভ (Shadow Price)** দেখে সিদ্ধান্ত নেওয়া। |
| **Red-Ocean / Exploitation Trap** | যে ব্যবসা শুধু আন্দাজে রিসোর্স ভাগ করে, সে অদরকারি জায়গায় টাকা আটকে রাখে এবং যে প্রতিদ্বন্দ্বী অপ্টিমাইজেশন জানে তার কাছে মার্জিনে হেরে যায়। |
| **Second-Order Effects** | অতিরিক্ত টাইট অপ্টিমাইজেশন (Zero Slack / Just-in-Time) স্বাভাবিক সময়ে খরচ কমায়, কিন্তু ছোট্ট সাপ্লাই চেইন ধাক্কায় পুরো সিস্টেম ধসে পড়ে। তাই বাস্তব ডিজাইনে **Robust Optimization** (নিরাপত্তা বাফার) রাখা জরুরি। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** প্রকৃতির সবখানেই অপ্টিমাইজেশন—মৌমাছির ষড়ভুজ চাক সর্বনিম্ন মোমে সর্বোচ্চ মধু ধরে, আলোর রশ্মি সর্বনিম্ন সময়ের পথ (Fermat's Principle) বেছে নেয়। অপচয় না করে সীমিত সম্পদের সর্বোত্তম ব্যবহার ইসলাম ও নৈতিকতারও মূল শিক্ষা (**ইসরাফ বা অপচয় বর্জন**)।
* **নৈতিক সীমারেখা (Red Lines):** অনেক কোম্পানি শুধুই "স্বল্পমেয়াদী মুনাফা সর্বোচ্চ করা"-কে Objective Function বানিয়ে শ্রমিকদের ন্যায্য মজুরি, পণ্যের মান ও পরিবেশের সুরক্ষাকে Constraint থেকে বাদ দিয়ে দেয়। নৈতিক অপ্টিমাইজেশনে **সততা, নিরাপত্তা ও ন্যায্য মজুরি** হলো অলঙ্ঘনীয় Hard Constraint।
* **আত্মমূল্যায়ন প্রশ্ন:** "আমার দৈনন্দিন সময় ও টাকার অপ্টিমাইজেশনে কি পরিবার, স্বাস্থ্য ও ইবাদতের জন্য হার্ড কনস্ট্রেইন্ট রাখা আছে, নাকি শুধুই কাজের চাপে সেগুলো বাদ পড়ে যাচ্ছে?"

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **Zero-Sum Game Theory**-র Minimax Theorem (John von Neumann) আর **Linear Programming-এর Strong Duality** আসলে একই গাণিতিক উপপাদ্যের দুই রূপ! আবার রোবোটিক্সের **Model Predictive Control (MPC)** প্রতি মিলিসেকেন্ডে একটি Convex Optimization সমস্যা সমাধান করে ঠিক করে ড্রোন বা রোবটের পরের মুহূর্তের থ্রাস্ট কত হবে।
* **"What If?" চ্যালেঞ্জ:** ধরো তুমি একটি জৈব খামার পরিচালনা করছ যেখানে ৩ একর জমি, সীমিত জৈব সার এবং সোলার পাম্পের নির্দিষ্ট পানি আছে। তুমি কীভাবে LP মডেল বানিয়ে একই সাথে ৩টি লক্ষ্য (লাভ, মাটির উর্বরতা, এবং সারা বছরের নিয়মিত আয়) সামঞ্জস্য করবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   * **কাগজ-কলমে নিজের ২-ভেরিয়েবল LP সমাধান:** একটা খাতায় $x$-অক্ষ আর $y$-অক্ষ আঁকো। ধরো তোমার সপ্তাহে ১০ ঘণ্টা পড়াশোনার সময় আছে—গণিত ($x$) আর কোডিং ($y$) মিলে $x + y \le 10$, কমপক্ষে ৩ ঘণ্টা গণিত ($x \ge 3$), কমপক্ষে ২ ঘণ্টা কোডিং ($y \ge 2$)। রেখাগুলো এঁকে মাঝের ঘেরা ত্রিভুজ (**Feasible Region**) শেড করো এবং ৩টি কোণা (Corner Points) চিহ্নিত করো।
   * **Feynman Test:** একজন বন্ধুকে ২ মিনিটে বোঝাও—"কেন সবচেয়ে ভালো উত্তর সবসময় বেড়ার কোণায় থাকে, মাঝখানে নয়?"
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডে একটি ৩য় কাজ যোগ করো (যেমন ব্যাটারি রিপ্লেসমেন্ট: ০.৫ ঘণ্টা, ৳৬০০ পার্টস, লাভ ৳৫০০) এবং দেখো নতুন অপ্টিমাল মিশ্রণ ও Shadow Price কীভাবে বদলে যায়।
3. **PhD+ (Research & Invention):** উপরের মোবাইল শপ সমস্যার জন্য পূর্ণসংখ্যা সমাধান (**ILP**) বের করতে একটি ছোট Branch-and-Bound ফাংশন লিখে প্রমাণ করো যে পূর্ণসংখ্যায় সর্বোচ্চ লাভ `(x=4, y=2) -> ৳6,200`।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. **প্রশ্ন ১:** Linear Programming-এ কেন অপ্টিমাল সমাধান সবসময় Feasible Region-এর কোনো না কোনো কোণায় (Vertex) পাওয়া যায়?
   <details><summary>উত্তর দেখো</summary>কারণ Objective Function একটি সমতল ঢাল (Linear) এবং Feasible Region হলো Convex। সমান ঢাল বেয়ে সর্বোচ্চ বা সর্বনিম্ন বিন্দুতে যেতে চাইলে সীমানার কোণায় গিয়েই থামতে হয়।</details>

2. **প্রশ্ন ২:** কোনো Constraint-এর Shadow Price শূন্য (`0`) হলে তার মানে কী?
   <details><summary>উত্তর দেখো</summary>তার মানে ওই রিসোর্সটি অপ্টিমাল সমাধানে পুরোপুরি শেষ হয়নি (Slack রয়ে গেছে)। তাই ওই রিসোর্স আরও বাড়ালেও মোট লাভে ১ টাকাও বাড়বে না।</details>

3. **প্রশ্ন ৩:** শুধু LP-এর ভগ্নাংশ উত্তর (`5.33`, `1.33`) কাছাকাছি পূর্ণসংখ্যায় রাউন্ড করলে কী ঝুঁকি থাকে?
   <details><summary>উত্তর দেখো</summary>রাউন্ড করা বিন্দুটি Constraint ভেঙে Feasible Region-এর বাইরে চলে যেতে পারে, অথবা আসল সেরা পূর্ণসংখ্যা সমাধান (ILP Optimum) মিস করতে পারে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (Feasible Region ও Corner Point-এর ধারণা সহজ বাংলায় বোঝাতে পারি)।
- [ ] `Decision Variables`, `Constraints`, `Convexity` ও `Shadow Price` বুঝেছি।
- [ ] Pure-Python `Simplex` কোড চালিয়ে Bottleneck Resource শনাক্ত করেছি।
- [ ] কাগজে নিজের একটি ৳০ ২-ভেরিয়েবল LP গ্রাফ এঁকে সমাধান করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Topology, Symmetry ও Group Theory](../17-topology-symmetry-and-group-theory-intuition/lesson-17-topology-symmetry-and-group-theory-donut-equals-coffee-mug.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
