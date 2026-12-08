# Tricks

## 对拍

布局：把 `gen.py`、`mini.py`、`correct.exe`（暴力，答案一定对）、`check.exe`（待测程序）放同一目录，运行 `python stress.py`。

`gen.py`：

```python
import random

t = random.randint(1, 5)
print(t)
for _ in range(t):
    n = random.randint(1, 8)
    a = [random.randint(1, 30) for _ in range(n)]
    b = [random.randint(1, 20) for _ in range(n)]
    print(n)
    print(*a)
    print(*b)
```
`stress.py`

```python
import subprocess, sys, time

gen, correct, check = "gen.py", "correct.exe", "check.exe"

def run(c, d=""):
    c = [sys.executable, c] if c.endswith(".py") else [c]
    try:
        p = subprocess.run(c, input=d, capture_output=True, text=True, timeout=5)
        return ("RE" if p.returncode else ""), p.stdout
    except subprocess.TimeoutExpired:
        return "TLE", ""

start = time.time()
for i in range(1, 1001):
    _, data = run(gen)
    ta, a = run(correct, data)
    tb, b = run(check, data)
    if ta or tb or a != b:
        print(ta or tb or "WA")
        print("input:", data, "correct:", a, "check:", b, sep="\n")
        break
else:
    print("AC", round(time.time() - start, 1), "s")
```

出错时打印 `RE`/`TLE`/`WA`（有 RE/TLE 优先于 WA）加 input/correct/check 三段后停止；全部通过打印 `AC` 加总耗时。

每题要改的只有两处：`gen.py` 的数据格式、`mini.py` 第一行的三个路径（exe 换成 `.py` 文件名也能跑）。生成小数据（n 从 2 开始，数值小而密），容易覆盖边界分支。

## C++ 随机数

竞赛/算法代码里尽量不要混用 `rand()/srand()` 和 `<random>`。推荐统一用 `mt19937`：质量更稳定、接口更清晰，也不会因为 `%` 写坏边界。

### 整数随机数

```cpp
mt19937 rng(42);  // 固定种子，便于复现

int randint(int l, int r) {
    assert(l <= r);
    return uniform_int_distribution<int>(l, r)(rng);
}
```

- `uniform_int_distribution<int>(l, r)` 是闭区间 `[l, r]`
- 不要手写 `rand() % len`，范围不整齐时会有偏差，`len = 0` 时还会直接炸

### 实数随机数

```cpp
uniform_real_distribution<double> unif01(0.0, 1.0);
double x = unif01(rng);  // [0,1) 上均匀分布
```

常用于概率接受，例如模拟退火里的 `if (unif01(rng) < probability)`。

### 随机打乱

```cpp
shuffle(a.begin(), a.end(), rng);
```

不要再用过时的 `random_shuffle`。

### 常见坑

1. **不要混用两套随机源**  
   例如一部分地方用 `rand()`，另一部分用 `mt19937`。这样结果难复现，也不方便调试。

2. **不要在循环里反复构造引擎**  
   错误写法：每次调用函数都 `mt19937 rng(time(0));`。短时间内种子可能相同，随机性会很差。

3. **区间端点要想清楚**  
   - `uniform_int_distribution<int>(l, r)` 是 `[l, r]`
   - `uniform_real_distribution<double>(0.0, 1.0)` 通常按 `[0, 1)` 用

4. **调试时优先固定种子**  
   例如 `mt19937 rng(42);`。这样出 bug 时可以稳定复现；最后需要多次随机实验时再换成时间种子。

### 时间种子写法

如果不需要复现、只想每次运行都不同，可以写：

```cpp
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
```

## 模拟退火

随机搜索：每步从当前解随机扰动出一个新解，更好就接受，更差以 exp(Δ/T) 的概率接受（Δ = 新解分数 − 当前解分数，Metropolis 准则）；温度 T 按冷却系数 α 从 T₀ 降到 T_min，T 越低越只接受好解。适合解空间巨大、没有靠谱贪心 / DP、允许近似的问题（背包、分组、在平面上找一个点）。总代价 = 步数 × 每步邻域的代价。

自己要定的三件事：

- 初始解：贪心解（背包按性价比装）比随机解稳，退火只负责微调。
- 邻域：小步扰动。背包 = 随机翻转一个物品 / 一换一交换；连续坐标 = 加一个和 T 成正比的随机偏移，温度越低步子越小。每步最好是 O(1) 的增量更新。
- 评价函数 score：越大越好。有硬约束时两种处理：不可行的邻域直接拒绝（硬约束），或者扣分但允许暂时不可行（惩罚函数）。

以 0-1 背包为例（随机源用上一节的 `rng` / `randint` / `unif01`，选法用位压缩，n ≤ 63）：

```cpp
int n;
long long m;
cin >> n >> m;
vector<long long> w(n), v(n);
for (auto& x : w) cin >> x;
for (auto& x : v) cin >> x;
unsigned long long full = (1ULL << n) - 1;

// 历史最优，只记可行解
unsigned long long bestMask = 0;
long long bestW = 0, bestV = 0;
auto update = [&](unsigned long long mask, long long cw, long long cv) {
    if (cw <= m && (cv > bestV || (cv == bestV && cw < bestW))) bestMask = mask, bestW = cw, bestV = cv;
};

// 初始解：按性价比贪心。交叉相乘比较避免除法；性价比相同时按编号，保证可复现
unsigned long long initMask = 0;
long long initW = 0, initV = 0;
{
    vector<int> idx(n);
    iota(idx.begin(), idx.end(), 0);
    sort(idx.begin(), idx.end(), [&](int p, int q) {
        if (v[p] * w[q] != v[q] * w[p]) return v[p] * w[q] > v[q] * w[p];
        return p < q;
    });
    for (int i : idx)
        if (initW + w[i] <= m) initW += w[i], initV += v[i], initMask |= 1ULL << i;
}
update(initMask, initW, initV);

// 评价：超重部分的平方扣分（惩罚函数版），当前解允许暂时不可行
auto score = [&](long long cw, long long cv) {
    long long over = max(0LL, cw - m);
    return (double)cv - 10.0 * over * over;
};

// 邻域：50% 翻转一个物品，50% 把一个已选换成一个未选；增量更新
auto step = [&](unsigned long long& mask, long long& cw, long long& cv) {
    if (rng() % 2 || mask == 0 || mask == full) {
        int i = randint(0, n - 1);
        if (mask >> i & 1) cw -= w[i], cv -= v[i];
        else cw += w[i], cv += v[i];
        mask ^= 1ULL << i;
    } else {
        int i, j;
        do i = randint(0, n - 1), j = randint(0, n - 1);
        while (i == j || ((mask >> i & 1) == (mask >> j & 1)));   // 必须一选一不选
        if (mask >> i & 1) swap(i, j);                            // i 没选、j 选了
        cw += w[i] - w[j], cv += v[i] - v[j];
        mask ^= 1ULL << i | 1ULL << j;
    }
};

// 外层按时间反复重启（每轮从最优解出发），内层是一轮固定步数的降温
auto t0 = chrono::steady_clock::now();
double limit = 0.8;                                              // 秒，按题时限留余量
while (chrono::duration<double>(chrono::steady_clock::now() - t0).count() < limit) {
    unsigned long long mask = bestMask;                          // 当前解：可以变差、可以不可行
    long long cw = bestW, cv = bestV;
    double s = score(cw, cv);
    for (double T = 20; T > 0.01; T *= 0.9999) {                 // T₀ → T_min，约 7.6 万步
        unsigned long long nmask = mask;
        long long nw = cw, nv = cv;
        step(nmask, nw, nv);
        double ns = score(nw, nv), delta = ns - s;
        if (delta >= 0 || unif01(rng) < exp(delta / T)) mask = nmask, cw = nw, cv = nv, s = ns;
        update(mask, cw, cv);
    }
}
cout << bestV << " " << bestW << "\n";
for (int i = 0; i < n; i++)
    if (bestMask >> i & 1) cout << i + 1 << " ";
cout << "\n";
```

硬约束版：`score` 改成 `return cv;`，新解超重就当作被拒绝（当前解不动，T 照常下降），在 `step` 之后加一行 `if (nw > m) continue;` 即可（for 循环的 `T *= 0.9999` 仍会执行）。

调参（30 件物品的作业数据、容量 80、30 个种子实测）：

- T₀、T_min 要和 score 的量级匹配：T₀ 取"典型 Δ"的几倍（价值差几到几十，取 20），T_min 远小于最小有意义的 Δ（0.01）。score 整体乘 100，T 也要乘 100。
- 固定步数时 α = (T_min / T₀)^(1/N) 恰好 N 步降到 T_min。α = 0.9999 从 20 到 0.01 约 7.6 万步；α = 0.99 只有几百步，根本退不了火。
- **重启比调惩罚系数管用**：同一份数据单轮 7.6 万步命中最优 12/30，重启 10 轮 29/30，50 轮 30/30；把 α 改成 0.99999（单轮 76 万步）也有 28/30。所以外层按时间多跑几轮，别把一轮拉得很长。
- 惩罚函数和硬约束各有胜负：作业数据上单轮惩罚版 12/30、硬约束版 9～11/30，换一组构造数据就反过来。拿不准两种都试，最后靠重启兜底。

坑：

- **Δ 是"新解 − 当前解"，不是"新解 − 最优解"**：当前解必须会被差解替换才叫退火，只跟最优解比就退化成随机爬山。当前解和历史最优分开存，历史最优只在可行且更好时更新。
- **别每步枚举全部邻域**：先列出全部翻转 O(n) + 全部交换 O(n²) 个邻居再随机挑一个，再 O(n) 重算价值，每步 O(n²)；直接随机抽一个移动 + 增量更新是 O(1)，同样时间能多跑几十倍步数。
- **惩罚版的答案只能记可行解**：当前解可能超重，`update` 里必须判 `cw <= m`。
- **交换邻域要"一选一不选"**：两个都选或都没选，异或后没变化；全选 / 全不选时只能翻转，do-while 前要判，否则永远抽不到合法的 (i, j)。
- 位压缩 n ≤ 63：`1ULL << 63` 合法但 `1ULL << 64` 是 UB，`1LL << 63` 也是 UB；n 更大改用 `vector<char>` 存选法。
- n = 0 时 `randint(0, -1)` 会 assert，先判掉。
- 固定迭代次数在 OJ 上不可控（机器快慢、多测），按 `chrono` 时间跑；对拍 / 复现时改成固定轮数。
- **交题别用固定种子**：hacker 能用同样的种子逐位复现你的搜索过程，再专门搜一个让搜索卡住的输入。对拍时用固定种子，交题前换成时间种子（写法见上一节）。
- 模拟退火是随机算法，对拍只能验证"答案可行 + 不比暴力差"，要换几十个种子看命中率；本地跑得好不代表评测机上也一样，重启轮数留够。

## 随机哈希（集合哈希）

把「两个集合是否相等」变成「两个 64 位整数是否相等」：给每个基本元素 x 随机一个数 h[x]，集合 S 的哈希 = 所有元素 h[x] 的异或。用在元素种类太多、集合存不下来也比较不了的场合。

为什么是对的：两个不同集合 X ≠ Y 碰撞 ⟺ ⊕（x ∈ XΔY）h[x] = 0。固定除某个 h[x₀] 以外的所有值，等式把 h[x₀] 唯一确定成 0，概率恰为 2⁻⁶⁴。所以期望误判次数 = 不相等的比较对数 ÷ 2⁶⁴，和集合大小、元素个数都无关。这个论证要求 h[x] 真的像随机数：位宽要够、来源要非线性且不可预测。

### 正确做法

```cpp
using u64 = unsigned long long;
struct SplitMix64 {                            // 非线性生成器，输出之间没有 GF(2) 线性关系
    u64 x;
    SplitMix64(u64 seed) : x(seed) {}
    u64 operator()() {
        x += 0x9E3779B97F4A7C15ULL;
        u64 z = x;
        z = (z ^ (z >> 30)) * 0xBF58476D1CE4E5B9ULL;
        z = (z ^ (z >> 27)) * 0x94D049BB133111EBULL;
        return z ^ (z >> 31);
    }
};

// 种子用三个来源混合，任何来源不可预测就够；对拍时换成固定数字
int anchor = 0;                                // 只为取地址
SplitMix64 rng(chrono::steady_clock::now().time_since_epoch().count()
               ^ random_device{}()
               ^ (u64)(uintptr_t)&anchor * 0x9E3779B97F4A7C15ULL);

u64 hval[N];                                    // N = 元素种类数；显式 64 位，别靠 #define int long long
for (int i = 0; i < N; i++) hval[i] = rng();    // 每个基本元素取一次
// 插入 x：s ^= hval[x]；删除 x：s ^= hval[x]（天然可撤销）；AΔB 的哈希 = hash(A) ^ hash(B)
```

- **位宽按比较次数定**：先估不相等的比较对数 M，要求 M / 2⁶⁴ 小到能忽略；n² 级的比较 64 位够，32 位必错。不够就双哈希（两组独立随机值，误判率变成平方）。
- **多重集要区分次数用求和版**：h[x] 在 [0, p) 均匀随机（p 取 2⁶¹ − 1 这类大质数，乘法用 `__int128`），哈希 = Σ cnt[x]·h[x] mod p，两个不同多重集碰撞的概率恰为 1/p。XOR 版只保留奇偶性，出现偶数次等于没出现。
- **种子要不可预测**：即使生成器没问题，固定种子时 h[x] 全部已知，对它们做高斯消元就能找到一组异或为 0 的小集合，据此构造输入。对拍、调试用固定种子，交题用上面的混合种子。
- **0 是合法哈希值**：空集的哈希就是 0，判存在用 `count` / `find`，别写 `if (mp[h])`。
- **能精确比较就别哈希**：元素种类有限、单个集合不大时，排序后放进 `map<vector<int>, int>` 之类精确比较，不依赖任何随机性。

### 错误做法

**直接拿 `mt19937_64` 的原样输出当哈希值**——这是最常见也最危险的写法。它在 GF(2) 上是线性的：第 i 个输出 oᵢ = B·Aⁱ·x（A 是状态转移矩阵，x 是初始状态）。取 A 的最小多项式 p（次数 19937），则 ⊕ p 的系数非零的那些 oᵢ = B·p(A)·x = 0，**对任何种子都成立**，换时间种子也救不了。p 能从前 2×19937 个输出的最低位用 Berlekamp–Massey 恢复，于是有一组固定的下标 D（实测只有 285 个），这些位置的哈希值异或恒为 0，足以构造出 WA 输入（原理见 [Sugar_fan 的博客](https://codeforces.com/blog/entry/153335)）。

修法任选其一：

- 换 splitmix64 这类非线性生成器（上面模板的写法）；
- 或对输出做 `rng() / 3`、`rng() % x`（x 不是 2 的幂）。

同样不行的：

- 只乘除 2 的幂：等于只取输出的某几位，仍然是线性的。
- `uniform_int_distribution(0, 2ⁿ−1)`：常见实现就是取低 n 位，同样线性。
- `rng() + 1`：能打破坏线性关系，但非线性部分的熵很低，已有针对它的构造，不推荐。

坑：

- **哈希数组的类型写死 `unsigned long long`**：`int hval[N]` 靠 `#define int long long` 才是 64 位，哪天删掉宏就悄悄变 32 位，样例和小对拍全过、大数据必错。
- `mt19937` 和 `mt19937_64` 只差一个后缀，前者只有 32 位；`rand()` 更少（MinGW 上 RAND_MAX = 32767）。
- 双哈希的两个哈希要用独立的随机值（同一个引擎连续取两次），别从第一个线性派生（`h2 = h1 * C`）：XOR 哈希下第一个碰撞时第二个也一起碰撞。
- 随机种子让 WA 无法本地复现：对拍阶段固定种子 + 暴力，确认算法没错，交题前再换成混合种子。