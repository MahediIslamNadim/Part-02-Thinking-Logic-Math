# Lesson 20: Markov Chains, Transition Matrices ও PageRank — শুধু বর্তমান অবস্থা জেনেই আগামীকালের আবহাওয়া, গ্রাহকের আচরণ আর Google-এর সেরা ওয়েবপেজ অনুমান করার গণিত

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে অতীতের বিশাল ইতিহাস ভুলে গিয়ে শুধু "এখন কী ঘটছে" তার সম্ভাবনার ছক (Transition Matrix) দিয়েই আগামীকালের আবহাওয়া, স্টক-বাজারের প্রবণতা এবং ইন্টারনেটের কোটি কোটি ওয়েবপেজের মধ্যে Google কোন পেজকে ১ নম্বরে দেখাবে (PageRank), তা নির্ভুলভাবে হিসাব করা যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-02-Thinking-Logic-Math` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 2: Applied Math` |
| **আনুমানিক সময়** | `৪৫ মিনিট পড়া + ৪০ মিনিট Python ও ৳০ পরীক্ষা` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: Probability ও স্মার্ট সিদ্ধান্ত](../03-probability-and-decisions/lesson-03-probability-luck-and-smart-decisions.md), [Lesson 19: Eigenvalues, Eigenvectors, SVD ও PCA](../19-eigenvalues-eigenvectors-svd-and-pca-intuition/lesson-19-eigenvalues-eigenvectors-svd-and-pca-from-zero.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-12-Programming-and-Algorithms`, `Part-15-AI-Math-and-Deep-Learning`, `Part-05-Game-Theory-and-World` |
| **Audio / Visual লিংক** | [Lesson 20 অডিও স্ক্রিপ্ট](lesson-20-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি যখন Google-এ কোনো কিছু সার্চ করো, তখন কোটি কোটি ওয়েবসাইটের ভেতর থেকে মাত্র আধা সেকেন্ডে সবচেয়ে নির্ভরযোগ্য পেজটা ১ নম্বরে কীভাবে আসে? কিংবা তুমি যখন ফোনের কিবোর্ডে "আমি আজকে..." লিখো, তখন কিবোর্ড কীভাবে পরের শব্দটা "যাব" বা "খাব" অনুমান করে ফেলে? এই দুই জায়গার পেছনেই কাজ করছে রাশিয়ান গণিতবিদ আন্দ্রেই মার্কভের তৈরি এক অসাধারণ গাণিতিক যন্ত্র—**Markov Chain**!
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকে ভাবেন ভবিষ্যৎ অনুমান করতে হলে গত ১০ বছরের প্রতিটি দিনের খুঁটিনাটি ইতিহাস মনে রাখতে হয়। কিন্তু বাস্তবে অনেক সিস্টেমে (যেমন লুডু খেলার ঘুঁটি, আবহাওয়ার ধাপ, বা ওয়েবসাইটের লিংক ক্লিক করা) পরের ধাপ কী হবে তা নির্ভর করে **শুধু তোমার বর্তমান অবস্থানের (Current State)** ওপর—তুমি সেখানে কোন রাস্তা ঘুরে এসেছ, তার ওপর নয়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো একটি ব্যাঙ পুকুরের তিনটি পদ্মপাতায় লাফায়—**রোদ পাতা**, **মেঘ পাতা**, আর **বৃষ্টি পাতা**। ব্যাঙটার স্মৃতিশক্তি মাত্র ১ সেকেন্ডের! সে মনে রাখতে পারে না গতকাল কোন পাতায় ছিল। সে শুধু দেখে সে **এখন** কোন পাতায় বসে আছে, আর সেখান থেকে পরের লাফে কোন পাতায় যাওয়ার সম্ভাবনা কত। মজার ব্যাপার হলো, ব্যাঙটা যদি এভাবে ১০০ বার লাফায়, তবে সে যে পাতা থেকেই শুরু করুক না কেন, দিনের শেষে তার কোন পাতায় কত শতাংশ সময় কাটবে তা একদম নির্দিষ্ট হয়ে যায়! এটাই হলো **Stationary Distribution**।
* **Mentor / Parent Read-Aloud Script:**
  > "ধরো একজন মানুষ কোনো ওয়েবসাইটে ঢুকে চোখ বন্ধ করে যেকোনো লিংকে ক্লিক করে করে ঘুরে বেড়াচ্ছে। হাজার হাজার বার ক্লিক করার পর যে পেজটায় তাকে সবচেয়ে বেশি বার পাওয়া যাবে, সেই পেজটাই কি ইন্টারনেটের সবচেয়ে গুরুত্বপূর্ণ পেজ নয়? Google ঠিক এই বুদ্ধিটাকেই গণিতে সাজিয়েছে!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Markov Property — Memoryless Rule):** ভবিষ্যতের অবস্থা $S_{t+1}$ কেবল বর্তমান অবস্থা $S_t$-এর ওপর নির্ভর করে:
   $$P(S_{t+1} \mid S_t, S_{t-1}, \dots, S_0) = P(S_{t+1} \mid S_t)$$
2. **মৌলিক নিয়ম ২ (Transition Matrix $T$):** প্রতিটি সারি (Row) বলে দেয় বর্তমান অবস্থা থেকে অন্য অবস্থায় যাওয়ার সম্ভাবনা কত। প্রতিটি সারির সব সংখ্যার যোগফল অবশ্যই **১.০ (১০০%)** হতে হবে।
3. **মৌলিক নিয়ম ৩ (Stationary Distribution ও PageRank):** তুমি যদি বর্তমান সম্ভাবনার ভেক্টর $\pi$ কে বারবার $T$ দিয়ে গুণ করো ($\pi_{t+1} = \pi_t T$), তবে কয়েক ধাপ পরেই সেটি আর বদলায় না—অর্থাৎ $\pi = \pi T$। এটি আসলে `Lesson 19`-এ শেখা **Eigenvector** যার **Eigenvalue = 1**! Google-এর **PageRank** অ্যালগরিদম এই নীতিতেই প্রতিটি ওয়েবপেজের গুরুত্ব মাপে, আর ডেড-এন্ড পেজে আটকে যাওয়া ঠেকাতে একটি **Damping Factor ($d = 0.85$)** যোগ করে (অর্থাৎ ১৫% সময় ইউজার র‍্যান্ডমলি নতুন কোনো পেজে চলে যায়)।

```mermaid
flowchart LR
    S["রোদ (Sunny)"] -->|"0.70"| S
    S -->|"0.20"| C["মেঘলা (Cloudy)"]
    S -->|"0.10"| R["বৃষ্টি (Rainy)"]
    C -->|"0.30"| S
    C -->|"0.40"| C
    C -->|"0.30"| R
    R -->|"0.20"| S
    R -->|"0.30"| C
    R -->|"0.50"| R
```

## ৪. Deep Math, Science & Engineering Layer (সমীকরণ, Python সিমুলেশন ও তুলনা)

* **মূল সমীকরণ (PageRank Formula):**
  $$PR(u) = \frac{1 - d}{N} + d \sum_{v \in \text{In}(u)} \frac{PR(v)}{L(v)}$$
  যেখানে $N$ হলো মোট পেজের সংখ্যা, $d = 0.85$ হলো ড্যাম্পিং ফ্যাক্টর, $\text{In}(u)$ হলো যে পেজগুলো $u$-কে লিংক দিয়েছে, এবং $L(v)$ হলো $v$ পেজের মোট আউটগোয়িং লিংক।

| মডেলের ধরন | মূল বৈশিষ্ট্য | বাস্তব উদাহরণ |
| :--- | :--- | :--- |
| **Regular Markov Chain** | যেকোনো অবস্থা থেকে যেকোনো অবস্থায় যাওয়া যায়; স্থির ভারসাম্যে পৌঁছায় | আবহাওয়া মডেল, গ্রাহক ব্র্যান্ড সুইচিং |
| **Absorbing Markov Chain** | এমন একটি অবস্থা আছে যেখানে ঢুকলে আর বের হওয়া যায় না ($P_{ii}=1$) | ঋণ খেলাপি (Default), গেমে "Game Over" |
| **Hidden Markov Model (HMM)** | আসল অবস্থা লুকানো থাকে, আমরা শুধু বাইরের সংকেত দেখি | ভয়েস রিকগনিশন, DNA সিকোয়েন্সিং |

* **কোড / Python সিমুলেশন (Runnable Python Simulation):**

```python
# Part 02 Lesson 20: Weather Markov Chain & 4-Page Google PageRank Simulation
# 1) 3-State Weather Markov Chain: [Sunny, Cloudy, Rainy]
T = [
    [0.70, 0.20, 0.10],  # From Sunny
    [0.30, 0.40, 0.30],  # From Cloudy
    [0.20, 0.30, 0.50],  # From Rainy
]
state = [1.0, 0.0, 0.0]  # Start 100% Sunny on Day 0
for _ in range(30):
    next_state = [0.0, 0.0, 0.0]
    for i in range(3):
        for j in range(3):
            next_state[j] += state[i] * T[i][j]
    state = next_state

print("=== Weather Markov Chain Stationary Distribution (Day 30) ===")
for name, prob in zip(["Sunny", "Cloudy", "Rainy"], state):
    print(f"  {name:8s}: {prob * 100:5.2f}%")

# 2) Mini PageRank (4 Web Pages: A, B, C, D) with damping factor d = 0.85
# Outgoing links: A->[B,C], B->[C], C->[A], D->[C]
links = {0: [1, 2], 1: [2], 2: [0], 3: [2]}
d = 0.85
n = 4
pr = [1.0 / n] * n
for _ in range(30):
    new_pr = [(1.0 - d) / n] * n
    for src, dsts in links.items():
        share = pr[src] / len(dsts)
        for dst in dsts:
            new_pr[dst] += d * share
    pr = new_pr

print("\n=== Mini Google PageRank Scores (d = 0.85) ===")
for name, score in zip(["Page A", "Page B", "Page C", "Page D"], pr):
    print(f"  {name}: {score:.4f}")
```

* **যাচাইকৃত আউটপুট (Verified Output):**

```text
=== Weather Markov Chain Stationary Distribution (Day 30) ===
  Sunny   : 45.65%
  Cloudy  : 28.26%
  Rainy   : 26.09%

=== Mini Google PageRank Scores (d = 0.85) ===
  Page A: 0.3725
  Page B: 0.1958
  Page C: 0.3941
  Page D: 0.0375
```

* **Edge Cases ও সীমাবদ্ধতা:**
  1. **Spider Trap / Dead-End Page:** কোনো ওয়েবপেজ থেকে যদি বাইরের কোনো লিংক না থাকে, তবে সাধারণ Markov Chain-এ পুরো সম্ভাবনা সেখানে গিয়ে আটকে যাবে। তাই PageRank-এ $(1-d)/N$ টেলিপোর্টেশন টার্ম যোগ করা বাধ্যতামূলক।
  2. **Long-Range Memory ভুলে যাওয়া:** মানুষের ভাষায় ১০ লাইন আগের চরিত্রের নাম মনে রাখতে সাধারণ ১-ধাপের Markov Chain ব্যর্থ হয়। ঠিক এই সীমাবদ্ধতা কাটাতেই আধুনিক `AI` ও `LLM`-এ **Transformer Attention** (`Part-15`) ব্যবহার করা হয়।

## ৫. Game Theory & World Lens (বাস্তব জীবনের কৌশল)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ওয়েবসাইট মালিকরা বেশি ট্রাফিক চায়, আর Google চায় সবচেয়ে ভালো উত্তর দেখাতে। |
| **Dominant Strategy** | শুধু নিজের পেজে হাজারটা কিওয়ার্ড না ঢুকিয়ে (Keyword Stuffing), এমন মানসম্মত কনটেন্ট বানানো যাতে অন্য নির্ভরযোগ্য সাইট তোমাকে রেফারেন্স দেয়। |
| **Red-Ocean / Exploitation Trap** | ভুয়া সাইট খুলে নিজেদের মধ্যে লিংক দেওয়া (Link Farm) — Google-এর Damping ও Anti-Spam আপডেটে এগুলো ধরা পড়ে র‍্যাংক হারায়। |
| **Second-Order Effects** | একজন মানুষের দৈনন্দিন অভ্যাসের ছোট Transition Probability (যেমন সকালে ফোন না ধরে বই পড়া) ০.৫ থেকে ০.৮ করলে কয়েক মাসে তার পুরো জীবনের Stationary State বদলে যায়! |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

Markov Property আমাদের এক গভীর আশার শিক্ষা দেয়: তোমার অতীত যতই ভুল বা ব্যর্থতায় ভরা হোক না কেন, তাওবা ও সঠিক সংকল্পের মাধ্যমে তুমি যদি **আজকের বর্তমান ধাপ (Current State)** এবং তোমার অভ্যাসের সম্ভাবনাগুলো বদলে ফেলো, তবে তোমার ভবিষ্যতের গন্তব্য সম্পূর্ণ বদলে যাবে। মানুষ কখনোই তার অতীতের বন্দী নয়—সঠিক দিক বদলালেই নতুন স্থিরতা আসে।

## ৭. Ultra-Creativity & Cross-Domain Synthesis (ESP ও নতুন উদ্ভাবন)

* **ESP স্মার্ট হোম প্রেডিক্টিভ এনার্জি সেভার:** একটি `ESP` বোর্ডের সাথে PIR মোশন সেন্সর লাগিয়ে ঘরের ৩টি জোন (বেডরুম, পড়ার টেবিল, বারান্দা) থেকে তোমার চলাচলের **Transition Matrix** শিখে নেওয়া যায়। তুমি বেডরুম থেকে বের হলেই যদি ৮০% সময় পড়ার টেবিলে যাও, তবে `ESP` আগে থেকেই টেবিলের লাইট হালকা জ্বালিয়ে দেবে এবং খালি ঘরের ফ্যান বন্ধ করে বিদ্যুৎ বাঁচাবে!
* **ক্রস-ডোমেইন সংযোগ:** `Part-02` এর Eigenvalue, `Part-12` এর Graph Algorithm এবং `Part-15` এর Reinforcement Learning (Markov Decision Process বা MDP)—সবগুলোই এই একই Transition Matrix-এর ওপর দাঁড়িয়ে আছে।

## ৮. Build-from-Scratch Challenge (হাতে-কলমে চ্যালেঞ্জ ও ৳০ হোম এক্সপেরিমেন্ট)

* **৳০ হোম এক্সপেরিমেন্ট ("কাগজে ৩-ঘরের কয়েন-টস Markov ওয়াক"):**
  ১. একটা সাদা কাগজে ৩টি বড় বৃত্ত আঁকো: **রোদ**, **মেঘ**, **বৃষ্টি**।
  ২. একটি বোতাম বা শস্যদানা **রোদ** ঘরে রাখো।
  ৩. একটি কয়েন টস করো: **রোদ** ঘরে থেকে Head উঠলে রোদেই থাকবে, Tail উঠলে মেঘে যাবে। **মেঘ** ঘরে Head উঠলে বৃষ্টিতে, Tail উঠলে রোদে। **বৃষ্টি** ঘরে Head উঠলে বৃষ্টিতেই থাকবে, Tail উঠলে মেঘে যাবে।
  ৪. এভাবে ২০ বার টস করে প্রতিবার কোন ঘরে পৌঁছালে তা দাগ দিয়ে গোনো। দেখবে ২০ ধাপেই তোমার হাতে-কলমে তৈরি প্রথম Markov Chain-এর হার বের হয়ে এসেছে!
* **Feynman Test:** একজন বন্ধুকে ১ মিনিটে বোঝাও—"শুধু গতকালের কথা ভুলে গিয়ে আজকের অবস্থা দিয়ে কীভাবে Google সেরা ওয়েবসাইট খুঁজে বের করে?"

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **একটি Transition Matrix-এর প্রতিটি সারির (Row) সংখ্যাগুলোর যোগফল সবসময় কত হতে হবে?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
সবসময় ১.০ (বা ১০০%) হতে হবে, কারণ বর্তমান অবস্থা থেকে পরের ধাপে কোনো না কোনো একটি অবস্থায় যাওয়ার মোট সম্ভাবনা ১০০%।
</details>

২. **আমাদের Python সিমুলেশনে ৪টি পেজের মধ্যে `Page C`-এর PageRank স্কোর সবচেয়ে বেশি (`0.3941`) হলো কেন?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
কারণ `Page A`, `Page B` এবং `Page D`—তিনটি পেজ থেকেই `Page C`-এর দিকে ইনকামিং লিংক রয়েছে, ফলে র‍্যান্ডম সার্ফার সবচেয়ে বেশি বার `Page C`-তে এসে পৌঁছায়।
</details>

৩. **PageRank-এ Damping Factor ($d = 0.85$) না রাখলে কী সমস্যা হতো?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
কোনো ওয়েবপেজে আউটগোয়িং লিংক না থাকলে (Dead-End) বা দুটি পেজ শুধু একে অপরকে লিংক দিলে (Spider Trap) পুরো র‍্যাংক স্কোর সেখানে আটকে যেত।
</details>

## ১০. Mastery Checklist ও Navigation

- [ ] আমি Markov Property ও Transition Matrix সহজ ভাষায় ব্যাখ্যা করতে পারি।
- [ ] আমি Python-এ Weather Markov Chain ও Mini PageRank সিমুলেশন চালিয়ে দেখেছি।
- [ ] আমি ৳০ কাগজ-কয়েনের ২০-ধাপের Markov ওয়াক পরীক্ষাটি করেছি।
- [ ] আমি বুঝেছি কীভাবে `ESP` মোশন সেন্সরের ডেটা দিয়ে স্মার্ট প্রেডিক্টিভ অটোমেশন বানানো যায়।

| আগের অধ্যায় | মাস্টার সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 19: Eigenvalues, Eigenvectors, SVD ও PCA](../19-eigenvalues-eigenvectors-svd-and-pca-intuition/lesson-19-eigenvalues-eigenvectors-svd-and-pca-from-zero.md) | [Part 02 README](../README.md) | আসছে (Lesson 21) |
