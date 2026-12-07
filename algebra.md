# 线性代数

面向竞赛，随用随补。当前：矩阵快速幂 / 高斯消元（解方程、行列式、实数版）/ 线性基。代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`。

## 矩阵快速幂

n×n 矩阵乘法 O(n³)，快速幂 O(n³ log k)。用来把"走 k 步"的线性递推压成矩阵幂，k 可以到 10¹⁸。

```cpp
const long long MOD = 1e9 + 7;
struct Mat {
    int n, m;
    vector<vector<long long>> a;
    Mat(int n_, int m_) : n(n_), m(m_), a(n_, vector<long long>(m_)) {}
    Mat operator*(const Mat& b) const {
        Mat c(n, b.m);
        for (int i = 0; i < n; i++)
            for (int k = 0; k < m; k++) {
                if (!a[i][k]) continue;         // 跳过 0 元素，稀疏矩阵能快很多
                for (int j = 0; j < b.m; j++)
                    c.a[i][j] = (c.a[i][j] + a[i][k] * b.a[k][j]) % MOD;
            }
        return c;
    }
};
Mat eye(int n) {                                // 单位阵
    Mat e(n, n);
    for (int i = 0; i < n; i++) e.a[i][i] = 1;
    return e;
}
Mat power(Mat a, long long k) {                 // a^k，k = 0 时是单位阵
    Mat r = eye(a.n);
    for (; k; k >>= 1, a = a * a)
        if (k & 1) r = r * a;
    return r;
}
```

用法：

- 斐波那契（f(1) = f(2) = 1）：`F.a = {{1, 1}, {1, 0}}`，`power(F, n − 1).a[0][0]` 就是 f(n)。
- 图上从 i 恰好走 k 步到 j 的路径条数 = 邻接矩阵 A 的 `power(A, k).a[i][j]`（带权边权为 1，无边为 0）。
- DP 转移优化：状态向量乘转移矩阵的 k 次幂，要求 n 巨大而状态数少（≤ 100）；转移随步数周期变化就按周期分段做幂。
- 矩阵乘法对 MOD 没要求（合数也行），只要 MOD < 2³¹ 乘法不溢出；要在矩阵里做除法 / 求逆元时才要求 MOD 是质数。

坑：

- **单位阵不是全 1 阵**：`k = 0` 的结果是单位阵，`eye` 只在对角线上是 1，别手写成全 1。
- **乘法没有交换律**：`A * B` 和 `B * A` 一般不相等。组合意义上"先走 B 的边再走 A 的边"是 `A * B`（行向量 × 矩阵的约定），写之前想清楚方向。
- `a[i][k] * b.a[k][j]` 两个都 < 2³¹ 时乘积 < 2⁶²，long long 不爆；累加超过两次就要取模，模板里每加一次就取。
- n ≥ 500 时一次乘法就 10⁸，别想用快速幂。这种题多半转移有特殊结构（常系数线性递推用 Cayley–Hamilton / 多项式取幂，或图是循环的用周期性）。

## 高斯消元

把增广矩阵消成简化行阶梯形，O(n³)。模质数版用逆元做除法，可以判无解 / 无穷多解；行列式版用辗转相减代替求逆元，任意模数都能用。

```cpp
long long qpow(long long a, long long k, long long p) {
    long long r = 1;
    for (a %= p; k; k >>= 1, a = a * a % p)
        if (k & 1) r = r * a % p;
    return r;
}
// 解 Ax = b（模质数 p），A 为 n×n，不改变传入的 a、b
// 返回 1：唯一解（写入 x）；-1：无解；-2：无穷多解
int gaussMod(vector<vector<long long>> a, vector<long long> b, long long p, vector<long long>& x) {
    int n = a.size(), row = 0;
    for (int col = 0; col < n; col++) {
        int piv = -1;
        for (int i = row; i < n; i++)
            if (a[i][col] % p) { piv = i; break; }
        if (piv == -1) continue;                 // 这一列没有主元，是自由变量
        swap(a[row], a[piv]), swap(b[row], b[piv]);
        long long inv = qpow(a[row][col], p - 2, p);
        for (int j = col; j < n; j++) a[row][j] = a[row][j] * inv % p;
        b[row] = b[row] * inv % p;
        for (int i = 0; i < n; i++) {            // 其他行的这一列全消成 0
            if (i == row || !a[i][col]) continue;
            long long f = a[i][col];
            for (int j = col; j < n; j++) a[i][j] = (a[i][j] - f * a[row][j] % p + p) % p;
            b[i] = (b[i] - f * b[row] % p + p) % p;
        }
        row++;
    }
    for (int i = row; i < n; i++)
        if (b[i] % p) return -1;                 // 系数全 0 但常数非 0
    if (row < n) return -2;                      // 有自由变量
    x.resize(n);
    for (int i = 0; i < n; i++) x[i] = b[i];     // 满秩时主元恰好在对角线上，右边就是解
    return 1;
}
// n×n 行列式，模 mod（质数、合数都行），不改变 a
long long det(vector<vector<long long>> a, long long mod) {
    int n = a.size();
    for (auto& r : a)
        for (auto& v : r) v %= mod;
    long long res = 1;
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            while (a[j][i]) {                    // 辗转相减，不需要逆元
                long long t = a[i][i] / a[j][i];
                for (int k = i; k < n; k++) a[i][k] = (a[i][k] - t * a[j][k] % mod + mod) % mod;
                swap(a[i], a[j]);
                res = (mod - res) % mod;         // 交换两行，行列式变号
            }
        }
        res = res * a[i][i] % mod;
    }
    return res;
}
// 实数方程组 Ax = b，要求有唯一解；列主元消元，返回 x
vector<double> gauss(vector<vector<double>> a, vector<double> b) {
    int n = a.size();
    for (int col = 0; col < n; col++) {
        int piv = col;
        for (int i = col + 1; i < n; i++)        // 选绝对值最大的做主元，减小误差
            if (abs(a[i][col]) > abs(a[piv][col])) piv = i;
        swap(a[col], a[piv]), swap(b[col], b[piv]);
        for (int i = col + 1; i < n; i++) {
            double f = a[i][col] / a[col][col];
            for (int j = col; j < n; j++) a[i][j] -= f * a[col][j];
            b[i] -= f * b[col];
        }
    }
    vector<double> x(n);
    for (int i = n - 1; i >= 0; i--) {           // 回代
        x[i] = b[i];
        for (int j = i + 1; j < n; j++) x[i] -= a[i][j] * x[j];
        x[i] /= a[i][i];
    }
    return x;
}
```

用法：

- 解方程组直接看 `gaussMod` 的返回值；无穷多解时自由变量可以任意赋值再回代得到一组特解。
- 行列式：`det`。MATRIX-Tree 定理：无向图生成树个数 = 度数矩阵减邻接矩阵（基尔霍夫矩阵）去掉任意一行一列后的行列式；有向图的外向树用出度矩阵减邻接矩阵、内向树用入度矩阵减邻接矩阵，去掉根 u 对应的行列。
- 逆矩阵：把 A 和单位阵拼成 n×2n 的矩阵做同样的消元，左边变成单位阵后右边就是 A⁻¹；左边变不成单位阵说明不可逆。
- 异或方程组：每行压成一个 `bitset`（n 个系数 + 1 个常数），消元把"乘减"换成异或；解的个数 = 2^(自由变量数)，出现 0 = 1 则无解。
- 实数版 `gauss` 只处理唯一解的情况；要判无解 / 多解就加 `fabs(主元) < eps` 的判断，和模质数版的结构一样。

坑：

- **模质数版要求 p 是质数**：用 `qpow(a, p − 2)` 求逆元，p 是合数时逆元可能不存在。任意模数求行列式用 `det`。
- **先判无解再判无穷多解**：零行对应非零常数是无解，必须在 `row < n` 之前检查，否则会把无解判成无穷多解。
- **`det` 里 swap 要变号**：`res = (mod − res) % mod`，漏了会得到相反数。模 2 时恰好看不出来（−1 ≡ 1），别被特例骗了。
- `det` 开头先把所有元素对 mod 取模，否则辗转相减里的 `a[i][i] / a[j][i]` 会按未取模的值算，结果错。
- `(a[i][j] - f * a[row][j] % p + p) % p`：减法取模要先 `+ p` 再取模，否则会出现负数。

## 线性基

一组数的线性基是若干个基向量，它们所有异或组合 = 原数集所有子集的异或值。`b[i]` 是最高位为 i 的基向量，值域 [0, 2⁶⁰)，插入 / 查询 O(60)。

```cpp
struct Basis {
    long long b[60] = {};                        // b[i]：最高位为 i 的基向量
    bool zero = false;                           // 能否用非空子集异或出 0
    bool insert(long long x) {                   // 返回 false：x 已经能被表出
        for (int i = 59; i >= 0; i--)
            if (x >> i & 1) {
                if (!b[i]) {
                    b[i] = x;
                    return true;
                }
                x ^= b[i];
            }
        zero = true;
        return false;
    }
    bool contains(long long x) {                 // x 能否被异或出来（0 总能）
        for (int i = 59; i >= 0; i--)
            if (x >> i & 1) {
                if (!b[i]) return false;
                x ^= b[i];
            }
        return true;
    }
    long long maxXor(long long x) {              // x 异或上某个子集能得到的最大值
        for (int i = 59; i >= 0; i--)
            if (!(x >> i & 1)) x = max(x, x ^ b[i]);
        return x;
    }
    void normalize() {                           // 消成"每个基向量只有自己的最高位"，kth 要用
        for (int i = 0; i < 60; i++)
            for (int j = i + 1; j < 60; j++)
                if (b[j] >> i & 1) b[j] ^= b[i];
    }
    long long kth(long long k) {                 // 能异或出的值里第 k 小（从 1 开始），不存在返回 -1
        normalize();
        if (zero) {
            if (k == 1) return 0;
            k--;
        }
        vector<long long> v;
        for (int i = 0; i < 60; i++) if (b[i]) v.push_back(b[i]);
        if (k >= (1LL << v.size())) return -1;
        long long res = 0;
        for (int i = 0; i < (int)v.size(); i++) if (k >> i & 1) res ^= v[i];
        return res;
    }
};
```

用法：

- 能否异或出 x：`contains(x)`；`insert` 返回 false 也说明 x 已经能被表出。
- 子集最大异或和：`maxXor(0)`；给定初值 x 再异或一个子集的最大值：`maxXor(x)`。最小值把条件反过来、`max` 换 `min`。
- 第 k 小异或值：`kth(k)`；0 能被非空子集表出时它算第 1 个。最小非零异或值 = `normalize()` 后最小的非零基向量。
- 带删除 / 区间询问：线性基不能撤销，离线按时间分治（每个数在它存在的时段内插入）。
- 求一组选法（哪些数异或得到 x）：`contains` 的过程中记录每次异或的 `b[i]` 是由哪些原数异或来的（插入时多维护一个 `mask[i]` 记录下标集合）。

坑：

- **`maxXor` 是让高位变 1**：条件写 `!(x >> i & 1)`，写成 `x >> i & 1` 再配 `max` 结果就不对了。
- **`kth` 前必须 `normalize`**：不规范化时基向量的低位不干净，按二进制位拼出来的不是第 k 小（模板里 `kth` 自己调了一次）。
- 值域是 `int` 就 30 位够用，但循环上界、数组大小要一起改；`kth` 里 `1LL << v.size()` 在位宽 ≥ 63 时溢出。
- 插入 0 也会把 `zero` 置为 true，这是对的：非空子集 {0} 确实异或出 0，第 k 小把 0 算进去没有问题。

## 线性代数一分钟速记

1. 矩阵快速幂：`eye` 是单位阵，乘法无交换律，O(n³ log k)。
2. 高斯：模质数用逆元，任意模用辗转相减；先判无解再判无穷多解；det 的 swap 要变号。
3. 线性基：`b[i]` 最高位是 i，`maxXor` 让高位为 1，`kth` 先 `normalize`。