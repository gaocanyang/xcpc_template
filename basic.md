# 基础算法

面向竞赛，随用随补。当前：二分（查找边界 / 二分答案 / 实数二分）、全排列枚举、快读、快速幂、欧拉筛、多元素最值。代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`。

## 二分查找

升序数组上找边界，单次 O(log n)。统一用左闭右开区间 `[l, r)`：`check(mid)` 为真则保留 `mid`（`r = mid`），为假则排除（`l = mid + 1`），循环结束时 `l == r`，即第一个满足 `check` 的下标，都不满足时就是 `r` 的初值 n。下表 `a` 为升序 `vector<int>`，`n = a.size()`。

| 需求 | 写法 | 结果 |
|---|---|---|
| 第一个 `>= x` | `lowerBound(a, x)` | 下标，不存在为 n |
| 第一个 `> x` | `upperBound(a, x)` | 下标，不存在为 n |
| 第一个 `== x` | `findFirst(a, x)` | 下标，不存在为 -1 |
| 最后一个 `== x` | `findLast(a, x)` | 下标，不存在为 -1 |
| 最后一个 `<= x` | `upperBound(a, x) - 1` | 下标，不存在为 -1 |
| 最后一个 `< x` | `lowerBound(a, x) - 1` | 下标，不存在为 -1 |
| x 的个数 | `upperBound(a, x) - lowerBound(a, x)` | 个数，不存在为 0 |
| 是否存在 x | `findFirst(a, x) != -1` | true / false |

```cpp
// 第一个 >= x 的下标（等价 lower_bound），不存在返回 n
int lowerBound(const vector<int>& a, int x) {
    int l = 0, r = (int)a.size();        // 左闭右开 [l, r)
    while (l < r) {
        int mid = l + (r - l) / 2;       // 防止 l + r 溢出
        if (a[mid] >= x) r = mid;        // mid 可能是答案，保留
        else l = mid + 1;                // mid 一定不是答案，排除
    }
    return l;                            // l == r
}

// 第一个 > x 的下标（等价 upper_bound），不存在返回 n
int upperBound(const vector<int>& a, int x) {
    int l = 0, r = (int)a.size();
    while (l < r) {
        int mid = l + (r - l) / 2;
        if (a[mid] > x) r = mid;
        else l = mid + 1;
    }
    return l;
}

// x 第一次出现的下标，不存在返回 -1
int findFirst(const vector<int>& a, int x) {
    int p = lowerBound(a, x);
    return p < (int)a.size() && a[p] == x ? p : -1;
}

// x 最后一次出现的下标，不存在返回 -1
int findLast(const vector<int>& a, int x) {
    int p = upperBound(a, x) - 1;
    return p >= 0 && a[p] == x ? p : -1;
}
```

只判存在（不要求第一个 / 最后一个）时可以用闭区间写法：

```cpp
// 闭区间 [l, r]，只判存在；有重复元素时不保证命中第一个
int l = 0, r = n - 1, pos = -1;
while (l <= r) {
    int mid = l + (r - l) / 2;
    if (a[mid] == x) {
        pos = mid;
        break;
    } else if (a[mid] < x) l = mid + 1;
    else r = mid - 1;
}
```

数组已升序时直接用 STL：

```cpp
bool exist = binary_search(a.begin(), a.end(), x);
int lo = lower_bound(a.begin(), a.end(), x) - a.begin();   // 第一个 >= x
int hi = upper_bound(a.begin(), a.end(), x) - a.begin();   // 第一个 > x
int cnt = hi - lo;                                         // x 的个数
// C++20：ranges::lower_bound(a, x)、ranges::binary_search(a, x)
```

用法：

- 例：`a = {1, 2, 2, 2, 3, 5}`，`x = 2`。`lo = lowerBound(a, x) = 1`，`hi = upperBound(a, x) = 4`，`[lo, hi)` 是所有 x 的位置，个数 `hi - lo = 3`；x 不存在时 `lo == hi`。
- 降序数组给 STL 传 `greater<int>()`，大小关系整体反过来：`lower_bound` 找第一个 `<= x`，`upper_bound` 找第一个 `< x`。
- `set` / `map` 上二分用成员函数 `s.lower_bound(x)`、`s.upper_bound(x)`。

坑：

- **溢出**：写 `mid = l + (r - l) / 2`，不要写 `(l + r) / 2`。下标一般不会爆，但二分答案的值域上界超过 4.6e18（如直接开 `LLONG_MAX`）时会爆 long long。
- **死循环**：`r = mid` 只能配 `while (l < r)` 和下取整，这样恒有 `mid < r`，区间每轮严格缩小。想写 `l = mid` 就必须上取整 `mid = l + (r - l + 1) / 2` 并配 `r = mid - 1`，否则 `r = l + 1` 时 `mid == l`，区间原地不动。
- **区间定义别混用**：`[l, r)` 配 `while (l < r)`，`[l, r]` 配 `while (l <= r)`。
- **先判越界再取值**：`lowerBound` 可能返回 n，`upperBound(a, x) - 1` 可能是 -1，直接读 `a[p]` 就越界。
- **`lower_bound(s.begin(), s.end(), x)` 用在 set / map 上是 O(n)**：迭代器不能随机访问，必须用成员函数。

## 二分答案

「最大值最小」「最小值最大」这类题：设 `check(v)` 表示「取值为 v 时是否可行」，要求可行的 v 在值域上连续（前半段全不可行、后半段全可行，或反过来），就可以在值域 `[LO, HI]` 上二分，复杂度 O(check 的代价 × log(HI − LO))。循环和上面一模一样：真则 `hi = mid`，假则 `lo = mid + 1`。

```cpp
// 求最小的可行 v（前半段全不可行、后半段全可行）。前提：HI 可行
long long lo = LO, hi = HI;
while (lo < hi) {
    long long mid = lo + (hi - lo) / 2;
    if (check(mid)) hi = mid;           // 可行：答案在 [lo, mid]
    else lo = mid + 1;                  // 不可行：答案在 [mid + 1, hi]
}
// lo == hi，即答案
```

```cpp
// 求最大的可行 v（前半段全可行、后半段全不可行）：转成「最小的不可行 v」再减 1
long long lo = LO, hi = HI + 1;         // HI + 1 是哨兵，保证存在不可行点
while (lo < hi) {
    long long mid = lo + (hi - lo) / 2;
    if (!check(mid)) hi = mid;          // 不可行：最小的不可行点在 [lo, mid]
    else lo = mid + 1;                  // 可行：在 [mid + 1, hi]
}
// 答案 = lo - 1；lo == LO 说明没有可行解
```

常见场景：

- 最大值最小，求最小的可行 v：分成 k 段使最大段和最小（`check(v)`：能否让每段和都不超过 v）、最短完成时间（`check(v)`：v 时间内能否完成）。
- 最小值最大，求最大的可行 v：n 个点里选 k 个使最小间距最大（`check(v)`：能否选到两两间距都不小于 v）、n 根绳子截出 k 段等长求最长（`check(v)`：能否截出 k 段长度不小于 v）。

坑：

- **check 必须单调**：可行的 v 必须是值域上连续的一段，否则结果没有意义，而且不会报错。
- **区间要包含答案**：求最小值时 HI 必须可行，否则循环停在 HI，不报错但答案错。可能无解时同样加哨兵 `hi = HI + 1`（`mid` 取不到 hi，不会被 check），结束后 `lo == HI + 1` 即无解。
- **最大值版不要直接写「可行则 `lo = mid`」**：它就是把条件取反后套同一个循环。真要那样写必须改成上取整 `mid = lo + (hi - lo + 1) / 2` 并配 `hi = mid - 1`。

## 实数二分

`check` 同样要单调，答案在 `[LO, HI]` 内。不用 `while (hi - lo > eps)` 控制精度，固定迭代 100 次：值域每次减半，足以收敛到 double 的精度极限。

```cpp
// 求满足 check 的最小实数
double lo = LO, hi = HI;
for (int it = 0; it < 100; it++) {
    double mid = (lo + hi) / 2;
    if (check(mid)) hi = mid;           // 求最大值时对调：可行 lo = mid，不可行 hi = mid
    else lo = mid;
}
// lo 即答案
```

坑：

- **`while (hi - lo > eps)` 会死循环**：eps 比当前量级的浮点间距还小时，`lo`、`hi` 一旦相邻，`(lo + hi) / 2` 只能舍入到二者之一，更新后区间不再缩小。
- **精度要求高时转整数**：`check` 里只有加减乘时，把答案和所有量放大 10^k 倍，在整数上二分。

## 枚举排列（next_permutation）

`next_permutation(b, e)` 把区间原地改成字典序下一个排列，返回 true；已经是最后一个排列时返回 false，并把区间排回升序。单次 O(n)，枚举全部 n! 个排列总代价 O(n·n!)。`prev_permutation` 方向相反。

```cpp
// 升序枚举全部 n! 个排列；有重复元素时不会重复生成
vector<int> a = {1, 2, 3};
sort(a.begin(), a.end());                    // 必须从最小的排列开始，否则漏掉「更小」的那些
do {
    // 当前排列就是 a
} while (next_permutation(a.begin(), a.end()));
```

```cpp
// 手写版：和 std 行为一致，原理是从右往左找第一个能变大的位置
bool nextPermutation(vector<int>& a) {
    int n = a.size(), i = n - 2;
    while (i >= 0 && a[i] >= a[i + 1]) i--;  // 后缀 a[i+1..] 是降序，不能再变大
    if (i < 0) {                             // 整个数组降序，已经是最后一个排列
        reverse(a.begin(), a.end());         // 和 std 一样还原成升序
        return false;
    }
    int j = n - 1;
    while (a[j] <= a[i]) j--;                // 后缀降序，第一个 > a[i] 的就是最小的可交换元素
    swap(a[i], a[j]);
    reverse(a.begin() + i + 1, a.end());     // 后缀改成升序，得到增量最小的下一个排列
    return true;
}
```

用法：

- 例：`a = {1, 2, 3}` 依次得到 123、132、213、231、312、321，共 6 个；第 7 次调用返回 false。
- 枚举下标而不是元素：`iota(p.begin(), p.end(), 0)` 后对 `p` 做全排列，用 `a[p[i]]` 取原数组，适合要在排列里带原始下标的题。
- 只重排前缀：`next_permutation(a.begin(), a.begin() + k)` 只枚举前 k 个位置，后面的元素保持不动。
- `string` 直接可用：`next_permutation(s.begin(), s.end())`，按字符的升序。
- 降序枚举用 `prev_permutation`，初态要先 `sort(a.begin(), a.end(), greater<int>())`。
- 去重是自动的：`{1, 1, 2}` 只生成 112、121、211 三个，不需要额外判重。

坑：

- **必须从升序开始**：不 `sort` 就直接枚举，第一次 `do` 处理的是给定顺序而不是最小排列，比它小的排列全部漏掉。
- **用 `do while`，不要写 `while`**：第一组排列就是初始序列本身，写成 `while (next_permutation(...))` 会把它漏掉。
- **n! 涨得极快**：10! = 3 628 800，11! ≈ 4×10⁷，12! ≈ 4.8×10⁸。全排列只适合 n ≤ 10 左右，n 更大要先想别的做法。
- **返回 false 时数组已被改回升序**：循环结束后别再假设 `a` 还是最后一个排列。
- **比较用的是 `operator<`**：自定义结构体要定义 `operator<` 或传比较器，且必须是严格弱序，否则行为未定义。
- **生成的只是「不同的值序列」**：`{1, 1, 2}` 只有 3 个排列而不是 6 个。如果题目按「不同下标算不同方案」计数，这个枚举会漏，得用 `iota` 枚举下标。

## 快读

`cin` / `cout` 关掉同步后已经够快，数据量特别大（上百万个数）或卡常时再用 `fread` 快读：一次把 1 MB 读进缓冲区，之后从内存里逐字符取，比逐次调用 `getchar` 快。

```cpp
// 第一步永远是关同步，大多数题到这就够了
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    // ...
}
```

```cpp
// fread 快读快写：只支持整数，read 到 EOF 返回 false，write 记得最后 flush
namespace fastio {
    const int BUFSZ = 1 << 20;                 // 1 MB
    char ibuf[BUFSZ], obuf[BUFSZ];
    int ip1 = 0, ip2 = 0, op = 0;

    inline char gc() {
        if (ip1 == ip2) {
            ip2 = (int)fread(ibuf, 1, BUFSZ, stdin);
            ip1 = 0;
            if (ip2 <= 0) return EOF;
        }
        return ibuf[ip1++];
    }
    template<class T>
    bool read(T& x) {                          // 支持负数；非数字字符全部跳过
        char c = gc();
        while (c != EOF && c != '-' && (c < '0' || c > '9')) c = gc();
        if (c == EOF) return false;
        bool neg = false;
        if (c == '-') { neg = true; c = gc(); }
        x = 0;
        while (c >= '0' && c <= '9') {
            x = x * 10 + (c - '0');
            c = gc();
        }
        if (neg) x = -x;
        return true;
    }
    inline void flushout() { fwrite(obuf, 1, op, stdout); op = 0; }
    template<class T>
    void write(T x, char end = '\n') {
        if (op > BUFSZ - 32) flushout();       // 快满了先刷，防止一个数写越界
        if (x < 0) { obuf[op++] = '-'; x = -x; }
        char tmp[24];
        int tp = 0;
        do { tmp[tp++] = char('0' + x % 10); x /= 10; } while (x);
        while (tp) obuf[op++] = tmp[--tp];
        obuf[op++] = end;
    }
}
using namespace fastio;

int main() {
    long long x, s = 0;
    while (read(x)) s += x;
    write(s);
    flushout();                                // 忘了这行最后一段输出会丢
    return 0;
}
```

用法：

- 多测读入：`while (read(n)) { ... }`，返回 false 即 EOF。
- `write` 的第二个参数是结尾字符，同一行多个数传 `' '`。

坑：

- **交互题不要用快读**：`fread` / 缓冲输出不会及时 flush，交互库会等你的输出，直接用关了同步的 `cin` 和 `endl`。
- **快读和 `scanf` / `cin` 不能混用**：`fread` 绕过了 stdio 的输入缓冲，混着读会把输入搞乱。同一份代码只用一套读入。
- `read` 遇到 EOF 返回 false，此时 `x` 的值没有意义，别拿来用。
- `read` 里的循环会跳过一切非数字字符（包括负号之外的所有内容），所以「读一个字符再按字符分支」的题不适用，用 `gc()` 自己写。
- 输出别忘了 `flushout()`；程序正常结束其实会 flush，但被 `exit` / 信号打断时缓冲区里的内容会丢。

## 快速幂

O(log n) 求 aⁿ mod p：把 b 拆成二进制，每一位决定要不要把当前的 a² 乘进答案。也用于矩阵快速幂（见 `algebra.md`）。

```cpp
// a^n mod p，O(log n)
long long power(long long a, long long b, long long p) {
    long long r = 1 % p;                       // p = 1 时答案是 0，不能写 r = 1
    a %= p;
    while (b > 0) {
        if (b & 1) r = r * a % p;
        a = a * a % p;
        b >>= 1;
    }
    return r;
}
```

用法：

- 求逆元：p 是质数时 `power(a, p - 2, p)`（费马小定理）。
- 大指数先降幂：b 给成 10¹⁰⁰ 之类的字符串时，按费马小定理先把指数对 p − 1 取模（p 质数），再代入。
- 判定可以用它验证同余式，别用浮点的 `pow`。

坑：

- **乘法溢出**：中间量都小于 p 时，`r * a` 最大约 p²。p ≤ 3×10⁹ 时 long long 放得下；p 更大就要用 `(__int128)r * a % p`。
- **`a %= p` 不能省**：a 可能本来就比 p 大，甚至接近 long long 上限，直接平方直接溢出。
- `r = 1 % p` 处理 p = 1：任何数模 1 都是 0。
- 指数 b 为 0 时结果应该是 1 % p；负指数没有意义，需要逆元时显式写成 `power(a, p - 2, p)`。

## 欧拉筛（线性筛）

O(n) 筛出 [2, V] 的所有质数：每个合数只被它的最小质因子筛掉一次，靠 `i % p == 0` 时 break 保证。普通埃氏筛是 O(n log log n)，绝大多数场合也够，但欧拉筛能在同一次循环里顺便求出最小质因子、欧拉函数等派生量。

```cpp
const int V = 1e7;
vector<int> pr;                                // 升序存 [2, V] 的所有质数
int spf[V + 1];                                // spf[x]：x 的最小质因子，x < 2 时为 0
bool comp[V + 1];                              // comp[i] = true 表示 i 是合数

void sieve() {
    for (int i = 2; i <= V; i++) {
        if (!comp[i]) pr.push_back(i), spf[i] = i;   // i 没被筛掉，是质数；质数的最小质因子是自己
        for (int p : pr) {
            if (p > V / i) break;              // p * i > V，后面更大，直接停
            comp[p * i] = true;
            spf[p * i] = p;                    // 此时 p 一定是 p * i 的最小质因子
            if (i % p == 0) break;             // 再往后 p 不是最小质因子，必须 break
        }
    }
}
```

用法：

- 质数个数：`pr.size()`。π(10⁷) = 664579，π(10⁸) = 5761455，可以用来对拍验证。
- 分解质因数：配合 `spf`，`while (x > 1) { int p = spf[x]; ...; while (x % p == 0) x /= p; }`，单次 O(log x)。
- 欧拉函数 φ、约数个数、莫比乌斯函数都在这个框架上加递推，不单独写筛。

V 很大或只要质数表时用 bitset 版：每位 1 bit，内存是 `bool` 数组的 1/8。注意这版筛的是**开区间 [2, N)**，上面那版是闭区间 [2, V]。边界直接写 `p * i >= N` 即可，不用 `p > V / i` 那种防溢出写法：N 开到 10⁹ 位已是 125 MB，这个量级下乘积爆不了 int。

```cpp
const int N = 1e8;                             // 筛 [2, N)，按数据范围开
bitset<N> np;                                  // np[x] = true 表示 x 不是质数；1 bit / 个数，10⁸ 约 12.5 MB，必须放全局
vector<int> prime;                             // 升序存 [2, N) 的所有质数

void sieve() {
    np[1] = true;                              // 之后 np[x] 可直接当"不是质数"用
    for (int i = 2; i < N; i++) {
        if (!np[i]) prime.push_back(i);
        for (int p : prime) {
            if (p * i >= N) break;             // 合法下标只到 N - 1，必须 >=：写 > 会在 p * i == N 时写 np[N] 越界
            np[p * i] = true;
            if (i % p == 0) break;
        }
    }
}
```

坑：

- **`if (i % p == 0) break;` 不能忘**：漏掉也能算对，但每个合数会被筛多次，退化成接近埃氏筛的复杂度。
- **`break` 要在标记之后**：先把 `comp[p * i]` 标了再判断，顺序反了会漏筛 p 恰好整除 i 时的那个合数。
- 边界用 `p > V / i` 判断乘法上界，别写 `p * i <= V`——虽然 int 范围内 V ≤ 10⁷ 不会溢出，V 开到 10⁹ 时 `p * i` 就爆 int 了。
- `V` 按题目数据范围开，别照抄 10⁷：全局数组开太大直接爆内存（10⁸ 的 `bool` 数组就是 100 MB）。
- **bitset 版边界必须是 `p * i >= N`**：`bitset<N>` 合法下标只到 N - 1，写 `>`（或等价的 `p > N / i`）会在 `p * i == N` 时写 `np[N]`。N 是 64 的倍数时这是真越界，会写坏 bitset 后面的内存；其他 N 只是踩到末尾填充位，`-O2` 下还会被当死存储优化掉，所以"能过"但不可靠。排查要加 `-D_GLIBCXX_DEBUG`，`-D_GLIBCXX_ASSERTIONS` 不检查 bitset 的 `[]`。

## 多元素最值（max / min）

`max(a, b)` / `min(a, b)` 只有两个值的重载，第三个位置是比较器，所以 `max(a, b, c)` 编译不过。三个及以上用花括号版本 `max({a, b, c})`（C++11 起）：元素个数不限，内部就是对列表跑一遍 `max_element`，O(k)。`min`、`minmax`、`ranges::max` 的写法完全对称，下面以 `max` 为例。

```cpp
int a = 3, b = 9, c = 5;
int mx = max({a, b, c});                       // 9：花括号里放任意个同类型的值
int mn = min({a, b, c, 0, -1});                // -1
int lo = max({a, b, c}, greater<int>());       // 3：第二个参数是比较器，反过来取就是最小值
auto [mn2, mx2] = minmax({a, b, c});           // 3 9：一次拿到最小和最大，类型是 pair<int, int>

// 结构体没写 operator< 时传比较器
struct P { int v; };
P p1{1}, p2{5}, p3{3};
P best = max({p1, p2, p3}, [](const P& x, const P& y) { return x.v < y.v; });

// 整个容器 / 数组用 max_element，返回迭代器
vector<int> v{1, 2, 3};
int mv = *max_element(v.begin(), v.end());     // 3
int idx = max_element(v.begin(), v.end()) - v.begin();   // 2：最大值的下标
```

```cpp
// C++20：ranges 版，容器直接传，不用写 begin / end
int r1 = ranges::max({a, b, c});               // 9
int r2 = ranges::max(v);                       // 3：按值返回，会拷贝一份
P best2 = ranges::max({p1, p2, p3}, {}, &P::v);   // p2：{} 是默认比较器，&P::v 是投影，按成员 v 比较
```

用法：

- 三方向转移，如编辑距离：`dp[i][j] = min({dp[i - 1][j] + 1, dp[i][j - 1] + 1, dp[i - 1][j - 1] + (s[i - 1] != t[j - 1])})`。
- 比较器 `cmp(x, y)` 的含义是 `x < y`，和 `sort` 一样必须是严格弱序；`max({...}, greater<int>())` 得到的是最小值。
- 最小最大都要：`auto [lo, hi] = minmax({a, b, c})`，返回 `pair<T, T>`。
- 要下标：`max_element(v.begin(), v.end()) - v.begin()`，并列最大时返回第一个；`minmax_element` 返回的是第一个最小和**最后一个**最大。
- 元素是大对象时用嵌套 `max(a, max(b, c))`：返回 `const T&`，不拷贝。

坑：

- **`max(a, b, c)` 编译不过**：双参数重载之外只有「两个值 + 比较器」这一种重载，第三个实参被当成比较器，g++ 报 `'__comp' cannot be used as a function`。要三个以上必须加花括号。
- **花括号里的类型必须完全一致**：`max({x, y, 0})`（x、y 是 `long long`）、`max({a, b, v.size()})`（`int` 和 `size_t`）、`max({1, 2.5})`、`max({string("b"), "a"})` 都报 `no matching function for call to 'max(<brace-enclosed initializer list>)'`，不会自动提升类型，嵌套写法同理。先统一写清楚：`max({x, y, 0LL})`、`max({a, b, (int)v.size()})`、`max({string("b"), string("a")})`。
- **花括号版按值返回，会拷贝**：每个元素先拷进临时列表，再拷贝一份返回，k 个元素共 k+1 次拷贝（实测 3 个元素拷 4 次）；`ranges::max(v)` 同样按值返回。`string`、`vector` 这类大对象放在循环里就慢了，改成嵌套 `max(a, max(b, c))` 或 `*max_element(...)`。不可拷贝的类型（`unique_ptr`）花括号版直接编译不过（`use of deleted function`），只能嵌套。
- **空容器是 UB**：v 为空时 `*max_element(v.begin(), v.end())` 解引用 `end()`，实测直接 RE；`-D_GLIBCXX_ASSERTIONS` 查不出来，`-D_GLIBCXX_DEBUG` 才会报 `attempt to dereference a past-the-end iterator`。`ranges::max(v)` 遇到空容器，两个开关下都会 assert（`__first != __last`），不开开关同样是 UB。取之前先判空。
- **C 风格字符串比的是地址**：`max({"b", "a"})` 能编译，返回的是地址更大的那个指针（实测返回 `"a"`），和内容无关，要比较内容先转 `string`。