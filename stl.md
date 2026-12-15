# STL（C++23）

面向竞赛。GCC 13 起支持大部分 C++23 库特性（zip / to / fold_left），`std::print` 需 GCC 14+（CF 选 GNU G++23 即可），`flat_map` 需 GCC 15+ 暂不可用。

## 复杂度速查

| 操作 | 复杂度 |
|---|---|
| vector push_back / pop_back / 随机访问 | 均摊 O(1) |
| vector insert / erase | O(n) |
| deque 两端 push/pop | O(1)，常数大 |
| sort | O(n log n) |
| stable_sort | O(n log n)，无额外内存时 O(n log² n) |
| nth_element | 平均 O(n) |
| lower_bound（随机访问迭代器） | O(log n) |
| set / map / multiset / multimap 单操作 | O(log n) |
| unordered_set / unordered_map | 平均 O(1)，最坏 O(n) |
| priority_queue push / pop | O(log n)，top 为 O(1) |
| bitset 位运算 / count | O(n/64) |
| next_permutation | O(n) |
| accumulate / reduce / partial_sum | O(n) |
| string += | 均摊 O(1)，拼接 O(len) |

## vector / array

```cpp
vector<int> v(n, -1);
vector<vector<int>> g(n), mat(n, vector<int>(m, -1));
v.reserve(n);
v.push_back(x);
v.pop_back();
v.insert(v.begin() + i, x);
v.erase(v.begin() + i);
v.erase(v.begin() + l, v.begin() + r);
reverse(v.begin(), v.end());
v.assign(n, 0);
v.data();
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());
int pos = lower_bound(v.begin(), v.end(), x) - v.begin();
```

- `v.data()` / `&v[0]` 可把 vector 传给要裸指针的函数（如 `scanf("%d", &v[0])`）。
- `array<int, N>` 比 C 数组好：能 `=` 整体赋值、能比较、能传值、有 `.size()`。

坑：

- `v.size()` 是无符号数。`v.size() - 1` 在空 vector 时下溢成 2⁶⁴−1，导致 `i < v.size() - 1` 死循环。写 `i + 1 < v.size()` 或先存 `int n = v.size()`。
- 扩容后所有迭代器、指针、引用全部失效；`erase` 后被删位置及之后的迭代器失效。要删多个边遍历边删时用 `it = v.erase(it)` 或标记载入新数组。
- `vector<bool>` 不是真容器，`v[i]` 是代理对象，`auto& x = v[i]` 编译错。要位图用 `vector<char>` 或 `bitset`。
- 大 vector 反复增长慢，能 `reserve` 就 reserve。

## string / stringstream

```cpp
s += t;
string u = s.substr(pos, len);
if (s.find(t) != string::npos) {}
s.front(), s.back(), s.pop_back();
sort(s.begin(), s.end());
to_string(x), stoi(s), stoll(s);
getline(cin, s);
s.starts_with(t);
s.contains(t);
stringstream ss(s);
string tok;
while (ss >> tok) {}
```

坑：

- `cin >> s` 遇空白断开；`cin >> n` 后直接 `getline` 会读到残留换行，先 `cin.ignore()`。
- `substr(pos, len)` 的 pos 越界抛异常（RE），len 超长不报错、自动截断。
- `stoi` 超出 int 范围抛 `out_of_range`，大数据用 `stoll` 或手写。
- 大量 `to_string` 输出很慢，卡时常手写数字转字符。
- stringstream 构造慢，巨量分割时改手写指针解析。

## stack / queue / deque / priority_queue

```cpp
stack<int> st; st.top();
queue<int> q; q.front(), q.back();
deque<int> dq; dq.push_front(x), dq.push_back(x);
priority_queue<int> pq;
priority_queue<int, vector<int>, greater<int>> pq_small;
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<>> pq_pair;
struct Cmp {
    bool operator()(const T& a, const T& b) const { return a.w > b.w; }
};
priority_queue<T, vector<T>, Cmp> pq_t;
```

- Dijkstra 惯用 `pair` 小根堆 `(dist, node)`，不支持 decrease-key 就**惰性删除**：弹出时若 `d > dist[u]` 跳过。
- 滑动窗口最值用 `deque` 存下标。

坑：

- `priority_queue` 默认是**大根堆**；自定义比较器语义与 sort 相反：比较器返回 true 的排"下面"，`a.w > b.w` 得到小根堆。
- 空栈 `top()`、空队列 `front()` 是 UB，不是异常。
- deque 内存不连续，不能 `&dq[i]` 当数组传；常数大，非双端需求用 vector。

## set / multiset

```cpp
set<int> s;
s.insert(x);
if (!s.insert(x).second) {} // 已存在，没插进去
s.erase(x);
auto it = s.lower_bound(x);
*it, *prev(s.end()), *s.rbegin();
s.contains(x);
auto node = s.extract(x);
```

- 常用三元组判断：`it = s.lower_bound(x)`，检查 `it != s.end() && *it == x`；前驱 `prev(it)`、后继 `next(it)`。
- `insert` / `emplace` 返回 `pair<iterator, bool>`，`.second` 为 false 表示 key 已存在、没插进去。判重直接 `if (!s.insert(x).second)`，一次查找搞定，比先 `count` 再 `insert` 少走一遍红黑树（map 的 `insert` / `emplace` 同理）。
- 只需判断"整体有没有重复"且不介意打乱顺序时，`sort` 后看 `adjacent_find(a, a + n) != a + n`：顺序数组对缓存友好，n 大时比 set 常数小不少。
- 结构体进 set 需要比较器：

```cpp
struct T {
    int a, b;
    bool operator<(const T& o) const { return a < o.a; }
};
```

坑：

- **multiset 的 `erase(x)` 删掉所有等于 x 的元素**；只删一个用 `s.erase(s.find(x))`，删前判 `find != end()` 否则 UB。
- 在 set 上必须用**成员** `s.lower_bound(x)`（O(log n)）；`std::lower_bound(s.begin(), s.end(), x)` 因迭代器不随机访问退化为 O(n)。
- 解引用 `end()` 是 UB，`lower_bound` 没命中时先判 `end()`。

## map / multimap / unordered_map

```cpp
map<int, int> mp;
mp[k]++;
mp.count(k), mp.contains(k), mp.find(k);
for (auto& [k, v] : mp) {}
auto [l, r] = mm.equal_range(k);
```

- 计数、上次出现位置、离散化（`mp[x] = ++cnt`）都是 `operator[]` 的经典用法。
- 遍历时 `mp[k]` 会插入默认值；遍历中若修改结构需当心迭代器失效（`it = mp.erase(it)` 是安全写法）。

坑：

- **`mp[k]` 对不存在的 key 会插入默认值 0**：查询存在性用 `count`/`contains`/`find`；`const map` 上 `[]` 直接编译错（这也是提醒你写错了）。
- `unordered_map` 最坏 O(n)，CF 可被针对性数据卡成 TLE，防 hack 用自定义哈希：

```cpp
struct chash {
    size_t operator()(uint64_t x) const {
        static const uint64_t r = chrono::steady_clock::now().time_since_epoch().count();
        x += r + 0x9e3779b97f4a7c15;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9;
        x = (x ^ (x >> 27)) * 0x94d049bb133111eb;
        return x ^ (x >> 31);
    }
};
unordered_map<long long, int, chash> mp;
```

- unordered 容器 rehash 后迭代器全部失效（引用不失效）。

## bitset

```cpp
bitset<100000> b;
b.set(i), b.reset(i), b.flip(i), b[i];
b.count(), b.any(), b.none(), b.all();
b << k, b >> k;
b & c, b | c, b ^ c, ~b;
b._Find_first(), b._Find_next(i);
```

- `_Find_first/_Find_next` 是 GCC 扩展，枚举所有 1 位：`for (int i = b._Find_first(); i < n; i = b._Find_next(i))`。
- 可行性 DP、可达性传递闭包、高维背包压位都靠它，n/64 的位运算加速。

坑：

- 长度必须是**编译期常量**；运行期长度用 `vector<char>` 或分块。
- `b[i]` 是第 i 位（低位在下标 0），`bitset<64>(x)` 与整数位一致。
- `to_ulong()` 超出 unsigned 范围抛异常，用 `to_ullong()`。

## algorithm 常用

```cpp
sort(a, a + n);
sort(v.begin(), v.end(), [](const T& x, const T& y){ return x.w < y.w; });
stable_sort(v.begin(), v.end());
nth_element(v.begin(), v.begin() + k, v.end());
partial_sort(v.begin(), v.begin() + k, v.end());
lower_bound(v.begin(), v.end(), x);
upper_bound(v.begin(), v.end(), x);
equal_range(v.begin(), v.end(), x);
binary_search(v.begin(), v.end(), x);
unique(v.begin(), v.end());
next_permutation(v.begin(), v.end());
min(a, b), max(a, b), min({a, b, c}), clamp(x, lo, hi);
minmax_element(v.begin(), v.end());
min_element(v.begin(), v.end(), greater{});
find(v.begin(), v.end(), x);
find_if(v.begin(), v.end(), pred);
count(v.begin(), v.end(), x);
count_if(v.begin(), v.end(), pred);
all_of / any_of / none_of(v.begin(), v.end(), pred);
copy(v.begin(), v.end(), back_inserter(w));
copy_if(v.begin(), v.end(), back_inserter(w), pred);
transform(v.begin(), v.end(), back_inserter(w), f);
set_intersection(a.begin(), a.end(), b.begin(), b.end(), back_inserter(c));
merge(a.begin(), a.end(), b.begin(), b.end(), back_inserter(c));
shuffle(v.begin(), v.end(), rng);
sample(a, a + n, back_inserter(w), k, rng);
rotate(v.begin(), v.begin() + k, v.end());
swap(a, b);
```

- `nth_element` 后 `v[k]` 即第 k 小（0-indexed），左边都 ≤ 它右边都 ≥ 它，求中位数/第 k 大 O(n)。
- `next_permutation` 全排列要**先 sort** 再 `do { } while (next_permutation(...));`，返回 false 时自动回到字典序最小。

坑：

- **sort 比较器必须严格弱序**：相等时必须返回 false。写 `<=` 会在数据重复时崩溃（CE 看不出来，运行时 RE 或乱序，开了 `_GLIBCXX_DEBUG` 才有 assert）。
- `lower_bound` / `binary_search` 的前提是**有序**，忘了 sort 结果全错但不报错。
- `unique` 只去**相邻**重复，必须先 sort；删除尾部要接 `v.erase(...)`。
- 比较 lambda 参数尽量写 `const T&`，写值传大结构体慢。

## numeric 与 bit

```cpp
accumulate(v.begin(), v.end(), 0LL);
reduce(v.begin(), v.end(), 0LL);
inner_product(a.begin(), a.end(), b.begin(), 0LL);
partial_sum(v.begin(), v.end(), pre.begin());
adjacent_difference(v.begin(), v.end(), d.begin());
iota(v.begin(), v.end(), 0);
gcd(a, b), lcm(a, b);
midpoint(l, r);
popcount(x), countl_zero(x), countr_zero(x);
bit_width(x), bit_ceil(x), bit_floor(x), has_single_bit(x);
__builtin_popcountll(x), __builtin_clzll(x), __builtin_ctzll(x);
```

- `partial_sum` 一行前缀和，`adjacent_difference` 一行差分还原。
- `bit_ceil(x)`：不小于 x 的最小 2 的幂；`bit_width(x)` = floor(log₂ x) + 1；`countl_zero` 配 `64 - countl_zero(x)` 求最高位位置。

坑：

- **`accumulate` 的初始值类型决定累加类型**：写 `0` 对 long long 数组会 int 溢出，必须 `0LL`。
- `lcm(a, b)` 内部先除后乘通常安全，但结果本身仍可能溢出目标类型。
- `__builtin_clz(0)`、`__builtin_ctz(0)` 是 UB，先保证非零；`std::countl_zero(0)` 返回位宽，安全。
- `inner_product` 前两段必须等长，自己保证。

## pair / tuple / 比较

```cpp
pair<int,int> p = {1, 2};
auto [x, y] = p;
tie(x, y) = make_pair(3, 4);
tuple<int,int,int> t{1, 2, 3};
auto [a, b, c] = t;
```

- pair 自带字典序比较，直接 sort / 进 set / 进 priority_queue 都行（Dijkstra 存 `(dist, node)`）。
- 想让结构体也自带全序比较，C++20 一行：`auto operator<=>(const T&) const = default;`（按成员声明序字典序）。

坑：

- 结构体的 `operator<` 忘写 `const` 会编译错（set/sort 都要求 const 可调用）。
- 结构化绑定不能在同一作用域重复声明同名。

## ranges 与 C++23 新特性

```cpp
ranges::sort(v);
ranges::sort(v, greater{});
ranges::sort(vp, {}, [](auto& p){ return p.second; });
ranges::reverse(v);
ranges::count(v, x);
ranges::lower_bound(v, x);
ranges::binary_search(v, x);
ranges::min(v), ranges::max(v), ranges::minmax(v, greater{});
for (int i : views::iota(0, n)) {}
for (auto& x : v | views::reverse) {}
for (auto [x, y] : views::zip(a, b)) {}
auto w = views::iota(1, n + 1)
       | views::transform([](int i){ return f(i); })
       | ranges::to<vector>();
ranges::fold_left(v, 0LL, plus{});
print("{} {}\n", a, b);
println("{}", ans);
```

- `ranges::xxx` 不用写两遍 begin/end，还能用**投影**直接按成员排序：`ranges::sort(vp, {}, &pair<int,int>::second)`（`{}` 表示默认升序）。
- `views` 是惰性视图，不产生新容器；需要落地成实体容器用 `| ranges::to<vector>()`（C++23）。
- `views::zip` 并行遍历两个序列，替代按下标双循环；`views::iota(0, n)` 替代 `for (int i = 0; i < n; i++)`。
- `fold_left` 是可带初值类型的 accumulate，`0LL` 初值防溢出。
- `std::print` / `std::println`（头文件 `<print>`，GCC 14+）：类型安全的格式化输出，比 cout 快且不易写错类型；格式串 `{}` 按顺序填参。

坑：

- 视图是惰性的，遍历**每次都重新计算**；`transform` 里放昂贵函数又在多处遍历同一视图会反复付费，先 `to<vector>()` 落地。
- `views::zip` 的长度取短的那个，另一个的尾部被静默丢弃。
- `print` 与 `cout` 混用注意顺序刷新，保险起见同一程序统一一种输出。

## 非 STL 但常驻

```cpp
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
rng() % n;
shuffle(v.begin(), v.end(), rng);
auto st = chrono::steady_clock::now();
cerr << chrono::duration<double>(chrono::steady_clock::now() - st).count() << "s\n";
numeric_limits<int>::max();
```

```cpp
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace __gnu_pbds;
tree<int, null_type, less<int>, rb_tree_tag,
     tree_order_statistics_node_update> tr;
tr.insert(x);
int rk = tr.order_of_key(x);
int kth = *tr.find_by_order(k);
tr.erase(x);
```

- pb_ds 的 tree（GCC 扩展）：`order_of_key` 是严格小于 x 的个数，`find_by_order(k)` 是第 k 小（0-indexed），可代替平衡树。
- `mt19937` 时间做种子，比赛防撞可用地址熵混合；调试时固定种子方便复现。

## 赛前一分钟坑点清单

1. sort 比较器写 `<` 不写 `<=`，相等返回 false。
2. multiset 只删一个：`s.erase(s.find(x))`。
3. set/map 二分用成员函数 `s.lower_bound`，不是全局版。
4. `mp[k]` 会插默认值，判存在用 `count` / `contains`。
5. 空容器 `v.size() - 1` 无符号下溢；`back()` / `top()` / `front()` 前先判空。
6. `accumulate` 初值写 `0LL`。
7. lower_bound 前先 sort；unique 前先 sort，且接 erase。
8. priority_queue 默认大根堆，小根堆 `greater<int>`。
9. unordered_map 被 hack 风险，关键场合换 map 或自定义哈希。
10. vector 扩容 / erase 后旧迭代器失效；`vector<bool>` 特殊，位图用 `vector<char>`。
11. `cin >>` 与 `getline` 混用先 `ignore()` 残留换行。
12. `__builtin_clz(0)` / `__builtin_ctz(0)` 是 UB。
13. 迭代中修改容器：`it = c.erase(it)`，map 遍历中删除别用 `mp.erase(k)` 后继续用旧 it。
14. 调试期加 `-D_GLIBCXX_DEBUG`（越界、迭代器失效直接 assert，交题前去掉）。
