# 计算几何

面向竞赛，随用随补。当前：点与向量 / 直线线段 / 多边形 / 静态凸包（Andrew）。代码默认 `#include <bits/stdc++.h>` 加 `using namespace std;`。Point / Line 及各判定函数的写法来自 jiangly 模板。

## 点与向量（Point）

点、向量共用 `Point<T>`：a − b 得到从 b 指向 a 的向量。T 一般取 long double，也可以取 long long。

```cpp
template<class T>
struct Point {
    T x, y;
    Point(T x_ = 0, T y_ = 0) : x(x_), y(y_) {}
    template<class U> operator Point<U>() const { return Point<U>(U(x), U(y)); }   // Point<long long> ↔ Point<double>
    Point& operator+=(const Point& p) & { x += p.x, y += p.y; return *this; }
    Point& operator-=(const Point& p) & { x -= p.x, y -= p.y; return *this; }
    Point& operator*=(const T& v) & { x *= v, y *= v; return *this; }
    Point& operator/=(const T& v) & { x /= v, y /= v; return *this; }
    Point operator-() const { return Point(-x, -y); }
    friend Point operator+(Point a, const Point& b) { return a += b; }
    friend Point operator-(Point a, const Point& b) { return a -= b; }
    friend Point operator*(Point a, const T& b) { return a *= b; }
    friend Point operator/(Point a, const T& b) { return a /= b; }
    friend Point operator*(const T& a, Point b) { return b *= a; }
    friend bool operator==(const Point& a, const Point& b) { return a.x == b.x && a.y == b.y; }
    friend istream& operator>>(istream& is, Point& p) { return is >> p.x >> p.y; }
    friend ostream& operator<<(ostream& os, const Point& p) { return os << '(' << p.x << ", " << p.y << ')'; }
};

template<class T>
struct Line {                       // 两点表示的直线或线段
    Point<T> a, b;
    Line(const Point<T>& a_ = Point<T>(), const Point<T>& b_ = Point<T>()) : a(a_), b(b_) {}
};

using P = Point<long double>;

template<class T> T dot(const Point<T>& a, const Point<T>& b) { return a.x * b.x + a.y * b.y; }
template<class T> T cross(const Point<T>& a, const Point<T>& b) { return a.x * b.y - a.y * b.x; }
template<class T> T square(const Point<T>& p) { return dot(p, p); }
template<class T> double length(const Point<T>& p) { return sqrt((double)square(p)); }
template<class T> double dist(const Point<T>& a, const Point<T>& b) { return length(a - b); }
template<class T> Point<T> rotate(const Point<T>& a) { return Point<T>(-a.y, a.x); }   // 逆时针转 90°
```

用法：

- `cross(a, b) > 0`：b 在 a 的逆时针方向（a 转到 b 不足 180°）；`|cross(a, b)|` 是 a、b 张成的平行四边形面积，三角形面积是它的一半。
- 点 p 在直线 a→b 的哪一侧：`cross(b - a, p - a)` 正左、负右、零共线。
- 夹角 `acos(dot(a, b) / length(a) / length(b))`，极角 `atan2(y, x)`，p 在直线 a→b 上的投影 `a + (b - a) * (dot(p - a, b - a) / square(b - a))`。
- 整数坐标的题直接读进 `P`：GCC 下 long double 有 64 位尾数，|坐标| < 2³¹ 时叉积精确，`== 0`、`> 0` 这类判断不需要 eps。输入本身是小数时才要 eps，把 `== 0` 换成 `fabs(x) < eps`、`> 0` 换成 `> eps`。
- 想用整数运算（如面积要输出分数）：`using P = Point<long long>`，|坐标| ≤ 10⁹ 时叉积不溢出。

坑：

- **类型别名别叫 `real`**：`using namespace std;` 后和 `<complex>` 的 `std::real` 冲突，编译错。同理距离函数别叫 `distance`（撞 `std::distance`），所以模板里叫 `dist`。
- **整数 P 上的除法是整数除法**：`lineIntersection`、`polygonArea`、投影里的 `/` 在 `Point<long long>` 上会截断。要交点、要精确小数就用 long double 的 P，或先用转换运算符转成 `Point<double>`。
- `Point(x_ = 0, y_ = 0)` 带默认参数，`P p = 3;` 能编译（得到 (3, 0)），别把标量直接当点用。

## 直线与线段

```cpp
template<class T> bool pointOnLineLeft(const Point<T>& p, const Line<T>& l) {   // p 在 a→b 左侧（严格）
    return cross(l.b - l.a, p - l.a) > 0;
}
template<class T> Point<T> lineIntersection(const Line<T>& l1, const Line<T>& l2) {   // 两直线交点，不平行才能用
    return l1.a + (l1.b - l1.a) * (cross(l2.b - l2.a, l1.a - l2.a) / cross(l2.b - l2.a, l1.a - l1.b));
}
template<class T> bool pointOnSegment(const Point<T>& p, const Line<T>& l) {   // 含端点
    return cross(p - l.a, l.b - l.a) == 0 && min(l.a.x, l.b.x) <= p.x && p.x <= max(l.a.x, l.b.x)
        && min(l.a.y, l.b.y) <= p.y && p.y <= max(l.a.y, l.b.y);
}
template<class T> double distancePS(const Point<T>& p, const Line<T>& l) {   // 点到线段
    if (dot(p - l.a, l.b - l.a) <= 0) return dist(p, l.a);
    if (dot(p - l.b, l.a - l.b) <= 0) return dist(p, l.b);
    return abs(cross(l.a - l.b, l.a - p)) / length(l.b - l.a);
}
// 0：不相交 1：严格相交（交点在两条线段内部） 2：重叠（p1、p2 是重叠段两端） 3：交于端点
template<class T> tuple<int, Point<T>, Point<T>> segmentIntersection(const Line<T>& l1, const Line<T>& l2) {
    if (max(l1.a.x, l1.b.x) < min(l2.a.x, l2.b.x)) return {0, Point<T>(), Point<T>()};
    if (min(l1.a.x, l1.b.x) > max(l2.a.x, l2.b.x)) return {0, Point<T>(), Point<T>()};
    if (max(l1.a.y, l1.b.y) < min(l2.a.y, l2.b.y)) return {0, Point<T>(), Point<T>()};
    if (min(l1.a.y, l1.b.y) > max(l2.a.y, l2.b.y)) return {0, Point<T>(), Point<T>()};
    if (cross(l1.b - l1.a, l2.b - l2.a) == 0) {
        if (cross(l1.b - l1.a, l2.a - l1.a) != 0) return {0, Point<T>(), Point<T>()};
        Point<T> p1(max(min(l1.a.x, l1.b.x), min(l2.a.x, l2.b.x)), max(min(l1.a.y, l1.b.y), min(l2.a.y, l2.b.y)));
        Point<T> p2(min(max(l1.a.x, l1.b.x), max(l2.a.x, l2.b.x)), min(max(l1.a.y, l1.b.y), max(l2.a.y, l2.b.y)));
        if (!pointOnSegment(p1, l1)) swap(p1.y, p2.y);
        if (p1 == p2) return {3, p1, p2};
        return {2, p1, p2};
    }
    auto cp1 = cross(l2.a - l1.a, l2.b - l1.a);
    auto cp2 = cross(l2.a - l1.b, l2.b - l1.b);
    auto cp3 = cross(l1.a - l2.a, l1.b - l2.a);
    auto cp4 = cross(l1.a - l2.b, l1.b - l2.b);
    if ((cp1 > 0 && cp2 > 0) || (cp1 < 0 && cp2 < 0) || (cp3 > 0 && cp4 > 0) || (cp3 < 0 && cp4 < 0))
        return {0, Point<T>(), Point<T>()};
    Point<T> p = lineIntersection(l1, l2);
    if (cp1 != 0 && cp2 != 0 && cp3 != 0 && cp4 != 0) return {1, p, p};
    return {3, p, p};
}
template<class T> double distanceSS(const Line<T>& l1, const Line<T>& l2) {   // 线段到线段
    if (get<0>(segmentIntersection(l1, l2)) != 0) return 0.0;
    return min({distancePS(l1.a, l2), distancePS(l1.b, l2), distancePS(l2.a, l1), distancePS(l2.b, l1)});
}
```

用法：

- 两线段是否相交：返回值 ≠ 0；要交点取 p1（状态 1、3 时 p1 == p2）。
- 两直线平行 `cross(b - a, d - c) == 0`；三点共线 `cross(b - a, c - a) == 0`。
- 点到直线（不是线段）的距离：`abs(cross(l.a - l.b, l.a - p)) / length(l.b - l.a)`。

坑：

- **`lineIntersection` 平行时除以 0**：得到 nan / inf 不报错，调用前先判 `cross != 0`。
- `distancePS` 用 `<= 0` 判断投影落在线段外，线段退化成一个点（a == b）时也正确；写成 `< 0` 会 0 / 0。
- `segmentIntersection` 全是精确比较，整数坐标直接用；坐标是小数时要自己加 eps。

## 多边形

```cpp
template<class T> bool pointInPolygon(const Point<T>& a, const vector<Point<T>>& p) {   // 含边界，顶点按顺序
    int n = p.size();
    for (int i = 0; i < n; i++)
        if (pointOnSegment(a, Line(p[i], p[(i + 1) % n]))) return true;
    int t = 0;
    for (int i = 0; i < n; i++) {
        auto u = p[i], v = p[(i + 1) % n];
        if (u.x < a.x && v.x >= a.x && pointOnLineLeft(a, Line(v, u))) t ^= 1;
        if (u.x >= a.x && v.x < a.x && pointOnLineLeft(a, Line(u, v))) t ^= 1;
    }
    return t == 1;
}
template<class T> T polygonArea(const vector<Point<T>>& p) {   // 逆时针为正，取绝对值即面积
    T s = 0;
    int n = p.size();
    for (int i = 0; i < n; i++) s += cross(p[i], p[(i + 1) % n]);
    return s / 2;
}
```

极角排序（以 o 为原点，[0, 2π)，上半平面在前，同向按距离）：

```cpp
auto quad = [](P v) { return v.y > 0 || (v.y == 0 && v.x > 0) ? 0 : 1; };
sort(p.begin(), p.end(), [&](P a, P b) {
    a -= o, b -= o;
    if (quad(a) != quad(b)) return quad(a) < quad(b);
    return cross(a, b) != 0 ? cross(a, b) > 0 : square(a) < square(b);
});
```

用法：

- 多边形面积 `abs(polygonArea(p))`，顶点顺时针时为负。
- 点在多边形内 `pointInPolygon`，边界算内。
- 极角排序后能做 Graham 扫描、按极角二分、统计"以原点为顶点的锐角/钝角对数"（旋转双指针）。

坑：

- `pointInPolygon` 要求多边形简单（不自交），自交多边形结果无定义。
- 极角排序的点不能和 o 重合（零向量没有极角，排序结果无意义）。

## 静态凸包（Andrew 单调链）

按 x 再按 y 排序，分别扫出下凸壳和上凸壳拼起来，O(n log n)。返回逆时针凸包，从最左下的点开始，**不含**边上的共线点，首尾不重复。

```cpp
vector<P> convexHull(vector<P> a) {
    sort(a.begin(), a.end(), [](const P& x, const P& y) {
        return x.x != y.x ? x.x < y.x : x.y < y.y;
    });
    a.erase(unique(a.begin(), a.end()), a.end());
    int n = a.size();
    if (n <= 2) return a;
    vector<P> h(2 * n);
    int k = 0;
    for (int i = 0; i < n; h[k++] = a[i++])                 // 下凸壳
        while (k >= 2 && cross(h[k - 1] - h[k - 2], a[i] - h[k - 1]) <= 0) k--;
    for (int i = n - 2, t = k + 1; i >= 0; h[k++] = a[i--]) // 上凸壳
        while (k >= t && cross(h[k - 1] - h[k - 2], a[i] - h[k - 1]) <= 0) k--;
    h.resize(k - 1);                                         // 最后一个点和起点重复
    return h;
}

// 点在凸包内（含边界），O(n)；凸包点数 < 3 时改用 pointInPolygon
bool inConvex(const vector<P>& h, const P& p) {
    int m = h.size();
    for (int i = 0; i < m; i++)
        if (cross(h[(i + 1) % m] - h[i], p - h[i]) < 0) return false;
    return true;
}
```

用法：

- 周长 `Σ dist(h[i], h[(i + 1) % m])`，面积 `abs(polygonArea(h))`。
- 要保留边上的共线点（题目要求输出凸包上所有点）：把两处 `<= 0` 改成 `< 0`。此时全部共线的点集会返回正反两遍（中间点出现两次），要特判。
- 凸包上二分（O(log n) 判点在凸包内、求切线）：h[0] 是最左下角，其余点相对 h[0] 的极角在 [−90°, 90°] 内按顺序递增，直接对 h 二分即可，不用再旋转。
- 旋转卡壳（直径、最大三角形、最小矩形覆盖）都在凸包上做，用到再补。

坑：

- **排序后必须 unique**：重复点相邻时 `a[i] - h[k - 1]` 是零向量，cross 恒为 0，会把合法的凸包点弹掉。
- `<= 0` 是严格凸（去共线点），`< 0` 是保留共线点，两处要一起改。
- 点数 ≤ 2 原样返回，用之前判 `h.size() >= 3`；全部共线时返回最左、最右两个端点，不是空。
- `h.resize(k - 1)` 去掉的是最后那个和起点重复的点，写成 `k` 会多一个点。

## 几何一分钟速记

1. 别名别叫 real，距离别叫 distance。
2. 整数坐标读进 `Point<long double>`，比较全精确，不要 eps；整数 P 上别做除法。
3. `cross(b − a, p − a)`：正左负右零共线；面积 = |cross| / 2。
4. 凸包：排序 → unique → 下壳 → 上壳 → `resize(k − 1)`，`<= 0` 去共线点，返回逆时针。