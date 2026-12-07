# 基础算法

面向竞赛，随用随补。当前：二分（查找边界 / 二分答案 / 实数二分）。代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`。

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
