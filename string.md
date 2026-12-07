# 字符串

面向竞赛，随用随补。当前：KMP（前缀函数）/ 字典树 Trie / Manacher / 后缀自动机 SAM / AC 自动机。代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`。SAM、AC 自动机、Manacher 的写法来自 jiangly 模板。

## KMP（前缀函数）

求模式串 s 的前缀函数 f：f[i] 是前缀 s[0, i) 的最长 border（相等真前缀 / 真后缀的长度），O(n)。用于在文本 t 中找 s 的所有出现、求周期、border 相关问题。

```cpp
// f[i]：前缀 s[0, i) 的最长 border 长度，f[0] = f[1] = 0
vector<int> kmp(const string& s) {
    int n = s.size();
    vector<int> f(n + 1);
    for (int i = 1, j = 0; i < n; i++) {
        while (j && s[i] != s[j]) j = f[j];      // 失配就退到次长 border
        if (s[i] == s[j]) j++;
        f[i + 1] = j;
    }
    return f;
}

// s 在 t 中所有出现的起点（0-indexed），允许重叠
vector<int> kmpMatch(const string& t, const string& s) {
    vector<int> f = kmp(s), pos;
    int n = s.size();
    for (int i = 0, j = 0; i < (int)t.size(); i++) {
        while (j && (j == n || t[i] != s[j])) j = f[j];   // 匹配满了也先退到 border
        if (t[i] == s[j]) j++;
        if (j == n) pos.push_back(i - n + 1);
    }
    return pos;
}
```

用法：

- 最小周期 p = n − f[n]；p 整除 n 且 f[n] > 0 时 s 由 s[0, p) 重复构成（至少两次）。要把 s 补成完整的周期串，还需补 (p − n mod p) mod p 个字符。
- s 的所有 Border 长度：f[n], f[f[n]], f[f[f[n]]], ... 一直跳到 0。
- 每个前缀在 s 中作为子串出现的次数：先把 `cnt[i] = 1`（i = 1..n，每个前缀在自己位置出现一次），再从 i = n 到 1 倒着 `cnt[f[i]] += cnt[i]`，则 `cnt[i]` 是前缀 s[0, i) 的出现次数（每个前缀的出现都同时是它 border 的出现）。
- 拼接技巧：`kmp(s + "#" + t)` 得到的 f 里，`f[i] == s.size()` 的每个 i 对应一次匹配，起点是 `i − 2·|s| − 1`。分隔符必须在 s、t 中都不出现。
- 求 t 的每个前缀的 Border：直接 `kmp(t)`。

坑：

- **f 的下标是前缀长度**：f[i] 对应 s[0, i)，不是 s[i]。常见的 π[i]（对应 s[0..i]）整体差 1，两种写法别混着抄。
- **匹配满了要回退**：找到一次匹配后 j == n，下一次比较前必须先 `j = f[n]`，否则比较 `s[n]` 逻辑错误，而且找不到重叠出现（"aa" 在 "aaa" 中有 2 次）。模板里的 `j == n` 就是在做这件事。
- `s` 为空串时 `kmpMatch` 无意义（每个位置都算匹配），用前判空。
- 周期结论只对"最小周期"成立：p ∤ n 时 s 不是周期串，但 n − f[n] 仍是最小周期。

## 字典树 Trie

把字符串按字符插入一棵 26 叉树，插入 / 查询 O(|s|)。根是 0 号节点，`trie[p][c]` 是 p 沿字符 c 的儿子，0 表示没有这个儿子。节点数上限是所有串总长 + 1，不是串的个数。

```cpp
const int N = 1e6 + 5;             // 节点数上限 = 所有串总长 + 1
int trie[N][26], cnt[N], tot;      // cnt[p]：以 p 结尾的串的个数

void trieInit() {                  // 多测：只清用过的 0..tot
    for (int i = 0; i <= tot; i++) memset(trie[i], 0, sizeof trie[i]), cnt[i] = 0;
    tot = 0;
}

void insert(const string& s) {
    int p = 0;
    for (char c : s) {
        int& q = trie[p][c - 'a'];
        if (!q) q = ++tot;
        p = q;
    }
    cnt[p]++;
}

// 返回 s 的末尾节点（cnt 即出现次数），不存在返回 -1
int query(const string& s) {
    int p = 0;
    for (char c : s) {
        p = trie[p][c - 'a'];
        if (!p) return -1;
    }
    return p;
}
```

01-Trie 是按二进制位建的 Trie，经典用法是查询 x 与集合中哪个数异或最大：从高位往低位走，能走和 x 当前位相反的边就走。

```cpp
const int B = 30;                  // 值域 [0, 2^B)
int trie[N][2], tot;               // 0 号是根

void insert(int x) {
    for (int p = 0, i = B - 1; i >= 0; i--) {
        int b = x >> i & 1;
        int& q = trie[p][b];
        if (!q) q = ++tot;
        p = q;
    }
}

// 集合非空时的 max(x ^ y)
int queryMax(int x) {
    int res = 0;
    for (int p = 0, i = B - 1; i >= 0; i--) {
        int b = x >> i & 1;
        if (trie[p][b ^ 1]) p = trie[p][b ^ 1], res |= 1 << i;
        else p = trie[p][b];
    }
    return res;
}
```

用法：

- 查「有多少个串以 s 为前缀」：`insert` 时每走到一个节点就 `pass[p]++`（另开一个数组），查询返回 `pass[末尾节点]`。
- 01-Trie 求最小异或：能走同位的边就走同位。
- 01-Trie 支持删除：每个节点记经过次数 `cnt[p]`，删除时沿途 `cnt[p]--`，查询时只走 `cnt > 0` 的边。

坑：

- **N 按总长开**：10⁶ 个长度为 10 的串需要 10⁷ 个节点，每个 26 × 4 = 104 字节。开不下就把 26 叉改成 `map` / `unordered_map`（慢）。
- **0 号既是根又是"空"标记**：新节点从 1 开始（`++tot`），查询时 `p = trie[p][x]` 变成 0 就是不存在，不判 0 继续往下走不会越界（`trie[0][x]` 永远是 0）但结果是错的。
- **多测别 memset 整个数组**：`memset(trie, 0, sizeof trie)` 一次是 N × 26 × 4 字节，多测几十次直接 TLE。只清 0..tot。
- 字符集不是小写字母时改偏移：数字用 `c - '0'`，大小写混合先把字符映射到 0..51。
- 01-Trie 的 B 要覆盖值域（值 < 2³⁰ 用 B = 30），负数先转成 unsigned。

## Manacher

O(n) 求出以每个位置为回文中心的最长回文半径。做法是把 s 每两个字符间插一个 `#` 得到 t，奇回文和偶回文的中心就都落在 t 的某个位置上。

```cpp
// r[i]：以 t[i] 为中心的回文半径（t 是 s 插 '#' 后的串），O(n)
vector<int> manacher(const string& s) {
    string t = "#";
    for (char c : s) t += c, t += '#';
    int n = t.size();
    vector<int> r(n);
    for (int i = 0, j = 0; i < n; i++) {
        if (2 * j - i >= 0 && j + r[j] > i) r[i] = min(r[2 * j - i], j + r[j] - i);   // 对称位置的信息
        while (i - r[i] >= 0 && i + r[i] < n && t[i - r[i]] == t[i + r[i]]) r[i]++;
        if (i + r[i] > j + r[j]) j = i;     // 更新右端点最远的回文
    }
    return r;
}
```

r[i] 的含义：t 中的回文是 t[i − r[i] + 1, i + r[i] − 1]，两端都是 `#`，对应 s 的区间 [(i − r[i] + 1) / 2, (i + r[i] − 3) / 2]（整数除法），长度 r[i] − 1。

例：s = "aba" 时 t = "#a#b#a#"，r = {1, 2, 1, 4, 1, 2, 1}，i = 3 得区间 [0, 2] 即 "aba"，长度 4 − 1 = 3；s = "abba" 时 r = {1, 2, 1, 2, 5, 2, 1, 2, 1}，i = 4 是两个 b 之间的 `#`，得区间 [0, 3] 即 "abba"。两个串的 Σ r[i] / 2 分别是 4（a、a、b、aba）和 6（a、a、b、b、bb、abba）。

用法：

- 最长回文子串长度：`max(r) − 1`；方案：取最大值的 i，按上面的公式算出 s 中的区间。
- 回文子串个数（位置不同就算不同）：Σ r[i] / 2，即每个中心的回文个数之和。
- i 为奇数时 t[i] 是字符，对应以 s[(i − 1) / 2] 为中心的奇回文；i 为偶数时 t[i] 是 `#`，对应以 s[i / 2 − 1]、s[i / 2] 之间为中心的偶回文。两种中心的回文个数都是 r[i] / 2。
- 以 i 为中心、长度为 L 的回文存在 ⟺ L ≤ r[i] − 1 且 L 与 r[i] − 1 同奇偶。

坑：

- **长度是 r[i] − 1**：不是 r[i]，也不是 2r[i] − 1（那是 t 中的长度）。
- **初值是 min(r[2j − i], j + r[j] − i)**：只抄对称点的 r 会越过已知回文的右边界，必须在 `j + r[j] − i` 处截断。
- 空串返回 {1}，最长回文为 0；单字符返回 {1, 2, 1}，最长回文为 1。

## 后缀自动机 SAM

把 s 的所有子串压缩到 O(n) 个状态里：状态是一组 endpos（右端点集合）相同的子串，`len` 是其中最长的，`link` 指向它的最长真后缀所在的状态（那个状态的 endpos 严格变大）。在线 extend 建自动机，节点最多 2n 个。

```cpp
struct SAM {
    static constexpr int ALPHABET_SIZE = 26;
    struct Node {
        int len, link;
        array<int, ALPHABET_SIZE> next;
        Node() : len{}, link{}, next{} {}
    };
    vector<Node> t;
    SAM() { init(); }
    void init() {
        t.assign(2, Node());
        t[0].next.fill(1);     // 虚节点 0：任何字符都转到初始状态 1
        t[0].len = -1;
    }
    int newNode() {
        t.emplace_back();
        return t.size() - 1;
    }
    int extend(int p, int c) {
        if (t[p].next[c]) {
            int q = t[p].next[c];
            if (t[q].len == t[p].len + 1) return q;
            int r = newNode();
            t[r].len = t[p].len + 1;
            t[r].link = t[q].link;
            t[r].next = t[q].next;
            t[q].link = r;
            while (t[p].next[c] == q) {
                t[p].next[c] = r;
                p = t[p].link;
            }
            return r;
        }
        int cur = newNode();
        t[cur].len = t[p].len + 1;
        while (!t[p].next[c]) {
            t[p].next[c] = cur;
            p = t[p].link;
        }
        t[cur].link = extend(p, c);
        return cur;
    }
    int extend(int p, char c, char offset = 'a') { return extend(p, c - offset); }
    int next(int p, int x) { return t[p].next[x]; }
    int next(int p, char c, char offset = 'a') { return next(p, c - offset); }
    int link(int p) { return t[p].link; }
    int len(int p) { return t[p].len; }
    int size() { return t.size(); }
};
```

建自动机（多串就把每个串都从 1 开始跑一遍，得到广义 SAM）：

```cpp
SAM sam;
int p = 1;                                    // 1 是初始状态（空串），0 是虚节点
for (char c : s) p = sam.extend(p, c);        // 返回值是当前前缀所在的状态
```

本质不同子串数：状态 v 代表长度在 (len[link[v]], len[v]] 内的所有子串。

```cpp
long long cnt = 0;
for (int v = 2; v < sam.size(); v++) cnt += sam.len(v) - sam.len(sam.link(v));
```

每个子串的出现次数（endpos 大小）：只有"是某个前缀"的状态初始 cnt 为 1，再沿 link 树自底向上累加。按 len 从大到小处理就是 link 树的拓扑序（恒有 len[link[v]] < len[v]）。

```cpp
vector<long long> cnt(2 * s.size() + 2);      // 节点数上限 2n + 2
for (int i = 0, p = 1; i < (int)s.size(); i++) {
    p = sam.extend(p, s[i]);
    cnt[p] = 1;                               // 前缀所在状态标 1（多串时改成 ++）
}
vector<int> ord(sam.size());
iota(ord.begin(), ord.end(), 0);
sort(ord.begin(), ord.end(), [&](int x, int y) { return sam.len(x) > sam.len(y); });
for (int v : ord) if (v >= 2) cnt[sam.link(v)] += cnt[v];

// 查询串 t：从 1 沿 next 走，每步判 0（走到 0 就不是子串，别再往下走）；否则 cnt[p] 是出现次数
int p = 1;
for (char c : t) {
    p = sam.next(p, c);
    if (!p) break;
}
```

最长公共子串：对 s 建 SAM，让 t 在上面走，cur 维护以 t 当前字符结尾的最长匹配长度。

```cpp
int p = 1, cur = 0, ans = 0;
for (char ch : t) {
    while (p > 1 && !sam.next(p, ch)) { p = sam.link(p); cur = sam.len(p); }   // 走不动沿 link 退
    if (sam.next(p, ch)) p = sam.next(p, ch), cur++;
    else cur = 0;                             // 退到初始状态还没有，重新开始
    ans = max(ans, cur);
}
```

字典序第 k 小的本质不同子串：f[v] 是从 v 出发能拼出的子串个数（含空串），按 len 从大到小递推，再逐位确定。

```cpp
vector<long long> f(sam.size());
vector<int> ord(sam.size() - 1);
iota(ord.begin(), ord.end(), 1);
sort(ord.begin(), ord.end(), [&](int x, int y) { return sam.len(x) < sam.len(y); });
for (int i = ord.size() - 1; i >= 0; i--) {   // len 从大到小，先算后继
    int v = ord[i];
    f[v] = 1;                                 // 空串
    for (int c = 0; c < 26; c++) if (sam.next(v, c)) f[v] += f[sam.next(v, c)];
}
string res;
int p = 1;
while (true) {                                // k 从 1 开始
    for (int c = 0; ; c++) {
        int q = sam.next(p, c);
        if (!q) continue;
        if (k <= f[q]) { res += 'a' + c; p = q; break; }   // 答案以 c 开头
        k -= f[q];
    }
    if (k == 1) break;                        // 答案就是当前的 res
    k--;                                      // 跳过 res 本身
}
```

坑：

- **0 是虚节点，别走到它**：`link[1] = 0`，而 0 的任何 next 都是 1，沿 link 回退时要写 `p > 1`，写 `p > 0` 会在 0 处误判成"有转移"。
- **cnt 标在 extend 的返回值上**：不是所有新建节点都算前缀，split 出来的 r 不标；而且必须建的时候顺手标，事后分不出哪些状态是前缀。单串每个前缀的状态唯一所以 `= 1`，多串同一个状态可能是多个串的前缀要 `++`。
- 本质不同子串数从 v = 2 开始加：v = 0、1 的 len 差正好是 −1 + 1 = 0，加不加结果一样，但别把循环写成 `v < sam.size() − 1` 漏掉最后一个。
- **内存**：每个节点 len + link + 26 个 int = 112 字节，最多 2n 个节点，n = 10⁶ 最坏 224 MB。内存卡得死（128 MB 的题）要换 `map` 版或把 next 压成 short。
- **`next(p, c)` 返回 0 表示没有转移，必须立刻停**：0 是虚节点，它的任何 next 都是 1，继续走会在 0 和 1 之间来回跳，最后停在 1 得到"整串的出现次数"。判子串时每走一步就判 0。
- 第 k 小子串带重复（出现几次算几个）：f[v] 的 1 换成上面的 cnt[v]（根节点不加），每到一个新状态先判 `k <= cnt[p]` 成立则结束，否则 `k -= cnt[p]` 再枚举出边（根节点跳过这一步，直接枚举出边）。

## AC 自动机

Trie 上建 fail 链（指向最长真后缀对应的节点），再把每个节点的空儿子补成 fail 的对应儿子，文本串就能 O(1) 一步转移。总复杂度 O(Σ|模式串| + |文本|)。

```cpp
struct AhoCorasick {
    static constexpr int ALPHABET = 26;
    struct Node {
        int len, link;
        array<int, ALPHABET> next;
        Node() : len{}, link{}, next{} {}
    };
    vector<Node> t;
    vector<int> ord;              // BFS 序（含根 1，不含虚节点 0），fail 树自底向上统计用
    AhoCorasick() { init(); }
    void init() {
        t.assign(2, Node());
        t[0].next.fill(1);        // 虚节点 0：任何字符都转到根 1
        t[0].len = -1;
        ord.clear();
    }
    int newNode() {
        t.emplace_back();
        return t.size() - 1;
    }
    int add(const string& s, char offset = 'a') {   // 插入模式串，返回末尾节点
        int p = 1;
        for (char c : s) {
            int x = c - offset;
            if (t[p].next[x] == 0) {
                t[p].next[x] = newNode();
                t[t[p].next[x]].len = t[p].len + 1;
            }
            p = t[p].next[x];
        }
        return p;
    }
    void work() {                 // 建 fail 链，把 next 补成"走不通就沿 fail 转"的转移
        queue<int> q;
        q.push(1);
        while (!q.empty()) {
            int x = q.front();
            q.pop();
            ord.push_back(x);
            for (int i = 0; i < ALPHABET; i++) {
                if (t[x].next[i] == 0) {
                    t[x].next[i] = t[t[x].link].next[i];
                } else {
                    t[t[x].next[i]].link = t[t[x].link].next[i];
                    q.push(t[x].next[i]);
                }
            }
        }
    }
    int next(int p, char c, char offset = 'a') { return t[p].next[c - offset]; }
    int link(int p) { return t[p].link; }
    int len(int p) { return t[p].len; }
    int size() { return t.size(); }
};
```

统计每个模式串在文本 t 中出现次数：文本每走一步给当前节点 +1，再在 fail 树上自底向上求和。模式串 i 出现的次数就是它末尾节点子树里的计数总和。

```cpp
AhoCorasick ac;
vector<int> end(n);
for (int i = 0; i < n; i++) end[i] = ac.add(p[i]);    // 模式串末尾节点
ac.work();

vector<long long> cnt(ac.size());
for (int i = 0, p = 1; i < (int)t.size(); i++) {
    p = ac.next(p, t[i]);
    cnt[p]++;
}
for (int i = ac.ord.size() - 1; i >= 0; i--) {     // BFS 逆序 = fail 树自底向上
    int v = ac.ord[i];
    cnt[ac.link(v)] += cnt[v];
}
// 答案：cnt[end[i]]
```

用法：

- 只判是否出现：cnt 换成 bool，`vis[ac.link(v)] |= vis[v]`。
- 文本串每到一个位置，沿当前节点的 fail 链走，经过的每个单词末尾节点都对应一个以当前位置结尾的模式串，在线匹配时直接用这条链。
- 多模式串匹配的 DP：状态记"当前在 AC 自动机的哪个节点、已匹配哪些模式串"，转移用 `next`，不经过单词节点的状态才合法。

坑：

- **必须先 `work()` 再用 `next`**：work 前 next 只有 Trie 边，走到空儿子返回 0；work 后空儿子已经指向 fail 的儿子，文本永远走不到 0。
- **根是 1，虚节点 0 的任何字符都转到 1**：文本从 `p = 1` 开始走，别从 0 开始。
- 相同模式串共用末尾节点，答案相同，不用特判。
- 统计出现次数别对每个文本位置沿 fail 链暴力跳，最坏 O(|t|·L)；用 BFS 逆序一次性累加。
- 模式串和文本串的字符偏移要一致（默认都是 `'a'`），数字串记得改。
- 内存同 SAM：112 字节 / 节点，节点数 = 模式串总长 + 2。

## 字符串一分钟速记

1. KMP：f[i] 是前缀 s[0, i) 的 Border；匹配满了先 `j = f[n]`；最小周期 n − f[n]。
2. Trie：N 按总长开，0 既是根又是空标记，多测只清 0..tot。
3. Manacher：长度 r[i] − 1，个数 Σ r[i] / 2，初值 `min(r[2j−i], j + r[j] − i)`。
4. SAM：从 1 开始 extend，沿 link 回退写 `p > 1`，cnt 标在 extend 返回值上，不同子串数 Σ (len − len[link])。
5. AC 自动机：add 完先 `work()`，文本从 1 开始走，fail 树统计用 BFS 逆序。