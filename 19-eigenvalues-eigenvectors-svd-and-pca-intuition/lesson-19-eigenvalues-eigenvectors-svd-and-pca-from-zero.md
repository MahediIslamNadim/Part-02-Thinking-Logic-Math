# Lesson 19: Eigenvalues, Eigenvectors, SVD ও PCA — কোটি পিক্সেলের ছবি আর জটিল ডেটাকে সবচেয়ে গুরুত্বপূর্ণ ২–৩টি অক্ষে চেপে ধরার গণিত

> **এক লাইনের মূল কথা:** যেকোনো ম্যাট্রিক্স রূপান্তরের (Matrix Transformation) ভেতর যে বিশেষ দিকগুলো কখনো ঘুরে যায় না (**Eigenvectors**) এবং সেই বরাবর প্রসারণের মাত্রা (**Eigenvalues**) — তা একদম শূন্য থেকে বুঝে **PCA**, **SVD**, **Google PageRank** এবং **AI ডেটা কম্প্রেশন** কীভাবে কাজ করে তার গাণিতিক ক্ষমতা অর্জন করবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-02-Thinking-Logic-Math` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | ৪৫ মিনিট পড়া + ৬০ মিনিট Build Challenge |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 18: Linear Programming ও Convex Optimization](../18-linear-programming-convex-optimization-and-resource-allocation/lesson-18-linear-programming-convex-optimization-and-resource-allocation.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-15-AI-Math-and-Deep-Learning`, `Part-16-Applied-AI-Vision-Edge`, `Part-10-Robotics-Mechanics-Control` |
| **Audio / Visual লিংক** | [প্লেইন-টেক্সট বাংলা অডিও স্ক্রিপ্ট](./lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** Google প্রতিদিন কোটি কোটি ওয়েবসাইটের মধ্যে কোন ওয়েবসাইটটি ১ নম্বরে দেখাবে তা কীভাবে ঠিক করে? কিংবা Face Recognition AI কীভাবে একটি ১০ লাখ পিক্সেলের মুখের ছবিকে মাত্র ৫০টি সংখ্যায় চেপে ধরে? অথবা ইঞ্জিনিয়াররা কীভাবে আগে থেকেই হিসাব করে ফেলেন কোন বাতাসের গতিতে একটি সেতু কাঁপতে কাঁপতে ভেঙে পড়বে? অবিশ্বাস্য হলেও সত্য — এই তিনটি সম্পূর্ণ ভিন্ন রহস্যের পেছনে কাজ করে মাত্র একটি গাণিতিক সমীকরণ: **$A\mathbf{v} = \lambda\mathbf{v}$**!
* **প্রচলিত ভুল ধারণা (Common Myth):** বিশ্ববিদ্যালয়ের ছাত্ররাও **Eigenvalue** আর **Eigenvector** নাম দুটি শুনেই ভয় পেয়ে মুখস্থ করতে বসে — অথচ এর আসল অর্থ একটি ৫ বছরের শিশুও একটা লাটিম বা রাবার ব্যান্ড দেখে বুঝে ফেলতে পারে! জার্মান শব্দ *Eigen*-এর অর্থই হলো "নিজস্ব" (Own / Characteristic)।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** একটি ঘূর্ণায়মান পৃথিবীর গ্লোবের কথা ভাবো! তুমি যখন গ্লোবটা ঘোরাও, তখন ঢাকা, লন্ডন, নিউইয়র্ক — সব শহরই গোল হয়ে ঘুরতে থাকে। কিন্তু ঠিক উত্তর মেরু থেকে দক্ষিণ মেরু বরাবর যে **অক্ষদণ্ড (Axis)** চলে গেছে, সেটি কিন্তু একটুও দিক বদলায় না — নিজের জায়গাতেই স্থির থাকে! এই যে পুরো দুনিয়া ঘুরে যাওয়ার পরও যে বিশেষ দিকটা দিক বদলায় না, গণিতে তাকেই বলে **Eigenvector**। আর যদি কোনো রাবারের চাদর টানলে একটি রেখা দিক না বদলে দ্বিগুণ লম্বা হয়ে যায়, তবে ওই "২ গুণ" সংখ্যাটিই হলো **Eigenvalue**!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো লাটিম ঘুরতে দেখেছ? লাটিমের চারপাশ বনবন করে ঘোরে, কিন্তু মাঝখানের সোজা কাঠিটা একটুও ঘোরে না — স্থির হয়ে দাঁড়িয়ে থাকে! গণিতের ভাষায় ওই স্থির অক্ষটার নামই Eigenvector। আজ আমরা শিখব কীভাবে এই অক্ষ খুঁজে বের করে বড় বড় ডেটাকে জাদুর মতো সহজ করা যায়।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (The Invariant Direction — $A\mathbf{v} = \lambda\mathbf{v}$):** সাধারণত কোনো ম্যাট্রিক্স $A$ দিয়ে একটি ভেক্টর $\mathbf{v}$-কে গুণ করলে ভেক্টরটি ঘুরে যায় এবং ছোট-বড় হয়। কিন্তু কিছু বিশেষ অশূন্য ভেক্টর আছে যাদের ওপর $A$ কাজ করলে তারা একটুও ঘোরে না — শুধু $\lambda$ গুণ লম্বা বা খাটো হয়! সেই ভেক্টর হলো **Eigenvector ($\mathbf{v}$)** আর স্কেলিং সংখ্যাটি হলো **Eigenvalue ($\lambda$)**।
2. **মৌলিক নিয়ম ২ (PCA — সবচেয়ে তথ্যবহুল অক্ষ খোঁজা):** ধরো তোমার কাছে ১০০টি ফিচারের জটিল ডেটা আছে। ডেটার Covariance Matrix-এর সবচেয়ে বড় Eigenvalue-এর Eigenvector (**PC1**) ঠিক সেই দিকটি দেখায় যেদিকে ডেটার বৈচিত্র্য (Variance) সবচেয়ে বেশি! ফলে বাকি কম গুরুত্বপূর্ণ অক্ষগুলো বাদ দিয়েও ৮০–৯৫% তথ্য অক্ষত রাখা যায়।
3. **কারণ ও ফলাফল (Cause & Effect):** বর্গাকার নয় এমন যেকোনো আয়তাকার ডেটা ম্যাট্রিক্স $M$ (যেমন একটি ছবি বা Netflix-এর মুভি রেটিং টেবিল)-কে **SVD (Singular Value Decomposition)** দিয়ে ৩টি সহজ ম্যাট্রিক্সে ভেঙে ফেলা যায়: $M = U \Sigma V^T$। এতে বিশাল ছবি ১০ গুণ কম মেমোরিতে সেভ করা যায়!

```mermaid
flowchart LR
    A["জটিল ডেটা / ছবি / নেটওয়ার্ক গ্রাফ (Matrix A)"] --> B["Eigen Decomposition / Power Iteration"]
    B --> C["প্রধান Eigenvectors (মূল অক্ষ / দিক)"]
    B --> D["Eigenvalues (প্রতিটি অক্ষের গুরুত্ব / শক্তি)"]
    C --> E["PCA / SVD কম্প্রেশন ও Google PageRank"]
    D --> E
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Eigenvalue Equation ও Characteristic Polynomial:**
  $$A\mathbf{v} = \lambda\mathbf{v} \iff \det(A - \lambda I) = 0$$
  ২. **Singular Value Decomposition (SVD):** যেকোনো $m \times n$ ম্যাট্রিক্স $M$-এর জন্য:
  $$M = U \Sigma V^T$$
  যেখানে $\Sigma$-র কর্ণের মানগুলো ($\sigma_1 \ge \sigma_2 \ge \dots$) হলো Singular Values (যা $M^T M$-এর Eigenvalue-এর বর্গমূল)।
  ৩. **Variance Captured Ratio (PCA):** প্রথম $k$টি অক্ষ মোট কত শতাংশ তথ্য ধরে রাখে:
  $$\text{Explained Variance} = \frac{\sum_{i=1}^{k} \lambda_i}{\sum_{j=1}^{n} \lambda_j} \times 100\%$$

* **প্রয়োগের তুলনামূলক টেবিল:**

| বাস্তব ক্ষেত্র | ম্যাট্রিক্স $A$ কী? | প্রধান Eigenvector কী বোঝায়? | Eigenvalue কী বোঝায়? |
| :--- | :--- | :--- | :--- |
| **Google PageRank** | ওয়েবসাইট লিংক গ্রাফ | প্রতিটি ওয়েবসাইটের র‍্যাংক স্কোর | $\lambda = 1$ (স্থিতিশীল ট্রাফিক) |
| **PCA (AI / Vision)** | ডেটার Covariance Matrix | ডেটার সর্বোচ্চ বৈচিত্র্যের অক্ষ | ওই অক্ষে তথ্যের পরিমাণ |
| **Bridge / Drone Vibration** | কাঠামোর Stiffness Matrix | কম্পনের ধরন (Mode Shape) | প্রাকৃতিক কম্পাঙ্ক ($\omega^2$) |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Pure-Python Power Iteration):**

```python
import math

# ২×২ সিমেট্রিক Covariance ম্যাট্রিক্স A = [[4, 2], [2, 3]]
A = [[4.0, 2.0], [2.0, 3.0]]
v = [1.0, 0.0]

# Power Iteration: বারবার A দিয়ে গুণ ও নরমালাইজ করলে ভেক্টরটি প্রধান Eigenvector-এ স্থির হয়
for step in range(1, 16):
    w = [A[0][0]*v[0] + A[0][1]*v[1], A[1][0]*v[0] + A[1][1]*v[1]]
    norm = math.hypot(w[0], w[1])
    v = [w[0]/norm, w[1]/norm]

# Rayleigh Quotient: lambda_1 = v^T * A * v
Av = [A[0][0]*v[0] + A[0][1]*v[1], A[1][0]*v[0] + A[1][1]*v[1]]
lam1 = v[0]*Av[0] + v[1]*Av[1]
# Trace(A) = lam1 + lam2 => lam2 = (4 + 3) - lam1
lam2 = (A[0][0] + A[1][1]) - lam1
variance_captured = lam1 / (lam1 + lam2) * 100.0

print(f"Dominant Eigenvalue (lambda_1): {lam1:.4f}")
print(f"Second Eigenvalue   (lambda_2): {lam2:.4f}")
print(f"Principal Eigenvector (PC1)   : [{v[0]:.4f}, {v[1]:.4f}]")
print(f"Variance Captured by PC1 alone: {variance_captured:.1f}%")
```

* **যাচাইকৃত আউটপুট (Verified Output):**
```text
Dominant Eigenvalue (lambda_1): 5.5616
Second Eigenvalue   (lambda_2): 1.4384
Principal Eigenvector (PC1)   : [0.7882, 0.6154]
Variance Captured by PC1 alone: 79.5%
```

* **Edge Cases ও Failure Modes:**
  1. **Feature Scaling না করা:** PCA চালানোর আগে ডেটা স্ট্যান্ডার্ডাইজ না করলে বড় ইউনিটের ফিচার (যেমন টাকায় আয় `50,000`) ছোট ইউনিটের ফিচারকে (যেমন বয়স `25`) পুরোপুরি চাপা দিয়ে দেবে!
  2. **Non-Linear Data:** ডেটা যদি বাঁকা সর্পিল (Spiral) আকারের হয়, তবে লিনিয়ার PCA ব্যর্থ হয় — তখন Kernel PCA বা Autoencoder লাগে।
  3. **Equal Eigenvalues:** যদি $\lambda_1 = \lambda_2$ হয় (যেমন নিখুঁত বৃত্ত), তবে Power Iteration নির্দিষ্ট একদিকে স্থির হতে পারে না।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ওয়েবমাস্টাররা চায় Google-এর ১ নম্বরে থাকতে; Google চায় সবচেয়ে বিশ্বাসযোগ্য পেজ দেখাতে। |
| **Dominant Strategy** | PageRank-এর মাধ্যমে Google এমন এক Eigenvector মেকানিজম বানিয়েছিল যেখানে কেবল স্প্যাম লিংক দিয়ে র‍্যাংক বাড়ানো কঠিন — বরং উচ্চ-মানের সাইট থেকে লিংক পাওয়াই সেরা কৌশল। |
| **Red-Ocean / Exploitation Trap** | জীবনে বা ব্যবসায় ১০০টি ক্ষুদ্র অপ্রয়োজনীয় কাজে (ছোট Eigenvalue) সময় নষ্ট করা হলো ফাঁদ; আসল সাফল্য লুকিয়ে থাকে শীর্ষ ১–২টি Principal Component-এ! |
| **Second-Order Effects** | PCA ও SVD ছাড়া আধুনিক LLM-এর LoRA (Low-Rank Adaptation) বা রিয়েল-টাইম ভিডিও/ছবি কম্প্রেশন সম্ভব হতো না। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** জীবনের হাজারো কোলাহল আর ব্যস্ততার মাঝে **Eigenvector**-এর মতো এমন একটি স্থির নৈতিক অক্ষ (ঈমান ও সত্যবাদিতা) থাকা জরুরি — দুনিয়ার পরিস্থিতি যতই ঘুরুক না কেন, যে অক্ষ কখনো বাঁকে না।
* **নৈতিক সীমারেখা (Red Lines):** ডেটা কম্প্রেশন বা PCA ব্যবহার করে যখন মানুষের ঋণ বা চাকরির সিদ্ধান্ত নেওয়া হয়, তখন যেন সংখ্যালঘু বা প্রান্তিক গোষ্ঠীর গুরুত্বপূর্ণ তথ্য 'ছোট Variance' বলে বাদ পড়ে বৈষম্য তৈরি না করে — তা নিশ্চিত করা ইঞ্জিনিয়ারের নৈতিক দায়িত্ব।
* **আত্মমূল্যায়ন প্রশ্ন:** আমার প্রতিদিনের কাজের তালিকায় কোন ১টি প্রধান অক্ষ (PC1) আমার জীবনের ৮০% ইতিবাচক ফলাফল বয়ে আনছে?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **LoRA (Low-Rank Adaptation)** — যা দিয়ে সাধারণ ল্যাপটপে বিশাল LLM ফাইন-টিউন করা হয় — তা আসলে SVD-এর সরাসরি প্রয়োগ! ওয়েট ম্যাট্রিক্সের কোটি কোটি প্যারামিটার না বদলে শুধু শীর্ষ কয়েকটি Singular Vector আপডেট করলেই পুরো AI নতুন দক্ষতা শিখে ফেলে!
* **ESP ও হার্ডওয়্যার সংযোগ:** একটি **ESP** বোর্ডের RAM মাত্র কয়েকশ কিলোবাইট। তাই ২০টি সেন্সরের রিডিং সরাসরি TinyML মডেলে না পাঠিয়ে ল্যাপটপে PCA চালিয়ে শীর্ষ ৩টি Principal Component-এর ওয়েট বের করে ESP-তে বসালে মেমোরি ও ব্যাটারি খরচ ৮৫% কমে যায়!
* **"What If?" চ্যালেঞ্জ:** কী হবে যদি তুমি তোমার গত ১ মাসের দৈনন্দিন সময়ের হিসাবকে একটি টেবিলে লিখে তার ওপর PCA চালিয়ে খুঁজে বের করো তোমার এনার্জি আর প্রোডাক্টিভিটির লুকানো প্রধান অক্ষ কোনটি?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):** একটি কলম বা লাটিম হাতে নিয়ে আঙুলের মাঝে ঘোরাও। দেখো কলমের বাইরের দিক ঘুরছে কিন্তু মাঝখানের অক্ষ স্থির (Eigenvector)! এরপর একটি কাগজে ১০টি ডট (বিন্দু) একটু তেরছা লাইন বরাবর আঁকো এবং স্কেল দিয়ে এমন একটি সোজা লাইন টানো যা সবগুলো ডটের সবচেয়ে কাছ দিয়ে যায় — ওটাই হলো তোমার হাতের আঁকা **PC1**! এবার ৫ বছরের শিশুকে গ্লোবের গল্প দিয়ে বুঝিয়ে **Feynman Test** পাস করো।
2. **Level 2–3 (Builder / Engineer):** উপরের Python Power Iteration কোডটিতে `A = [[10.0, 1.0], [1.0, 2.0]]` বসিয়ে চালাও এবং দেখো `PC1` একাই কত শতাংশ Variance দখল করে।
3. **PhD+ (Research & Invention):** একটি ৪-পেজের মিনি ইন্টারনেট গ্রাফের Transition Matrix বানিয়ে Python-এ Power Iteration চালিয়ে হাতেকলমে **Google PageRank** ভেক্টর বের করো (Damping Factor $d = 0.85$ সহ)।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. $A\mathbf{v} = \lambda\mathbf{v}$ সমীকরণে $\mathbf{v}$ এবং $\lambda$ কী নির্দেশ করে?
<details>
<summary>উত্তর দেখো</summary>
$\mathbf{v}$ হলো Eigenvector (যে বিশেষ দিকটি ম্যাট্রিক্স $A$ প্রয়োগেও ঘুরে যায় না), আর $\lambda$ হলো Eigenvalue (সেই দিক বরাবর ভেক্টরটি কত গুণ প্রসারিত বা সংকুচিত হলো)।
</details>

2. উপরের Python সিমুলেশনে `A = [[4, 2], [2, 3]]` ম্যাট্রিক্সটির দুটি Eigenvalue-এর যোগফল `5.5616 + 1.4384 = 7.0` হওয়ার গাণিতিক কারণ কী?
<details>
<summary>উত্তর দেখো</summary>
যেকোনো বর্গাকার ম্যাট্রিক্সের সব Eigenvalue-এর যোগফল সর্বদা তার কর্ণের উপাদানগুলোর যোগফল বা Trace-এর সমান হয় ($4 + 3 = 7$)।
</details>

3. PCA প্রয়োগের আগে ডেটা Feature Scaling না করলে কী সমস্যা হয়?
<details>
<summary>উত্তর দেখো</summary>
বড় সংখ্যা বা বড় ইউনিটের কলামটি কৃত্রিমভাবে বেশি Variance দেখায় এবং অন্য গুরুত্বপূর্ণ ছোট-স্কেলের ফিচারগুলোকে চাপা দিয়ে দেয়।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (গ্লোব ও লাটিমের উপমা দিয়ে Eigenvector বোঝাতে পারি)।
- [ ] $A\mathbf{v} = \lambda\mathbf{v}$, `Power Iteration`, `PCA` ও `SVD`-এর মূল ধারণা বুঝেছি।
- [ ] `Google PageRank`, `LoRA` এবং `ESP` ডেটা কম্প্রেশনে এর ব্যবহার জেনেছি।
- [ ] **Build-from-Scratch Challenge** ও Python সিমুলেশন সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Linear Programming ও Simplex](../18-linear-programming-convex-optimization-and-resource-allocation/lesson-18-linear-programming-convex-optimization-and-resource-allocation.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
