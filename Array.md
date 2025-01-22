# Array
### 704. 二分查找
middle的值再检测后要向前或向后移动一位不然会导致无法跳出循环（int除法导致边界不变）
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = nums.size()-1;
        while (left<=right) {
            int middle = left + (right - left) / 2;
            std::cout<<middle<<endl;
            if (target>nums[middle]) {
                left = middle + 1;
            } else if (target<nums[middle]) {
                right = middle - 1;
            } else {
                return middle;
            }
        }
        return -1;
    }
};
```
### 977. 有序数组的平方
#### 非递减顺序数组

**非递减顺序数组**（non-decreasing order array）是指数组中元素按升序排列，但允许相邻元素相等。换句话说，对于数组中的任意两个相邻元素 `a[i]` 和 `a[i+1]`，满足以下条件：


---

#### 特点

1. 数组中的元素可以严格递增（如 `[1, 2, 3, 4]`），也可以包含重复元素（如 `[1, 2, 2, 3]`）。
2. 不允许出现 `a[i] > a[i+1]` 的情况。

---

#### 示例

#### **非递减数组**
- `[1, 1, 2, 3, 5]`
- `[7, 7, 7, 7]`
- `[2, 4, 6, 8]`

#### **不是非递减数组**
- `[5, 4, 3, 2]`（严格递减）
- `[1, 3, 2, 4]`（包含一个逆序对 `3 > 2`）
---
在算法设计中，非递减顺序数组通常用于排序操作或二分查找的基础。
使用确定大小的vector并用索引插入值相较于insert，push_back等动态方法更高效率(时间，空间)
```cpp
class Solution {
public:
    vector<int> sortedSquares(vector<int>& nums) {
        int f = 0;
        int e = nums.size() - 1;
        int n = nums.size() - 1;
        std::vector<int> vec(nums.size());

        while(e>=f) {
            //int v_e = nums[e] * nums[e];
            //int v_f = nums[f] * nums[f];

            if(abs(nums[f])>=abs(nums[e])) {
                vec[n--] = nums[f] * nums[f];
                f++;
            }
            else {
                vec[n--] = nums[e] * nums[e];
                e--;
            }
        }

        return vec;
    }
};
```
### 209. 长度最小的子数组
笨方法 效率态度
```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int res, t;
        for(res=1; res<=nums.size(); res++) {
            t = 0;
            for(int i=0; i<res; i++) {
                t += nums[i];
            }
            if (t>=target) {
                return res;
            }
            else {
                for(int i=0; i<nums.size()-res; i++) {
                    //cout<<i<<endl;
                    t = t - nums[i] + nums[i+res];
                    if (t>=target) return res;
                }
            }
            
        }
        return 0;
    }
};
```
新方法while中必须包含=，因为等于target的情况下减去一个元素必然小于target，所以下一个循环必然无法进入。
```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int res = nums.size()+1;
        int subL;
        int index = 0;
        int s = 0;
        for (int i=0; i<nums.size(); i++) {
            s += nums[i];
            while (s>=target) {
                subL = i - index + 1;
                if (subL<res) res = subL;
                s -= nums[index++];
            }
        }
        if (res==nums.size()+1) return 0;
        return res;
    }
};
```
### 59. 螺旋矩阵 II
二维数组加边框和取中心的方法：
```cpp
vector<vector<int>> vec(n+2, vector<int>(n+2, 0));
for (int i = 0; i < n + 2; ++i) {
	vec[0][i] = 1;         // 第一行
    vec[n + 1][i] = 1;     // 最后一行
    vec[i][0] = 1;         // 第一列
    vec[i][n + 1] = 1;     // 最后一列
 }        
vector<vector<int>> middleVec(n, vector<int>(n, 0));
for (int i = 1; i <= n; ++i) {        // 从第 1 行到第 n 行
		for (int j = 1; j <= n; ++j) {    // 从第 1 列到第 n 列
				middleVec[i - 1][j - 1] = vec[i][j]; // 将中间部分赋值给新矩阵
		}
}
```
打印数组
```cpp
for (const auto& row : vec) {
		for (const auto& elem : row) {
				cout << elem << " ";
}
cout << endl;
```
在数组外加一圈边框，碰到非空位置就转向
```cpp
class Solution {
public:
    vector<vector<int>> generateMatrix(int n) {
        vector<vector<int>> vec(n+2, vector<int>(n+2, 0));
        for (int i = 0; i < n + 2; ++i) {
            vec[0][i] = 1;         // 第一行
            vec[n + 1][i] = 1;     // 最后一行
            vec[i][0] = 1;         // 第一列
            vec[i][n + 1] = 1;     // 最后一列
        }
        int x = 1;
        int y = 1;
        int index = 0;
        vector<vector<int>> dir = {
            {0, 1},
            {1, 0},
            {0, -1},
            {-1, 0}
        };
        int val = 1;
        vec[x][y] = val;
        int dx = dir[index][0];
        int dy = dir[index][1];
        while (val<=n*n) {
            if (vec[x+dx][y+dy]!=0) index++;
            dx = dir[index%4][0];
            dy = dir[index%4][1];
            vec[x][y] = val;
            val++;
            x += dx;
            y += dy;
        }
        vector<vector<int>> middleVec(n, vector<int>(n, 0)); // 创建新的二维 vector，大小为 n x n
        for (int i = 1; i <= n; ++i) {        // 从第 1 行到第 n 行
            for (int j = 1; j <= n; ++j) {    // 从第 1 列到第 n 列
                middleVec[i - 1][j - 1] = vec[i][j]; // 将中间部分赋值给新矩阵
            }
        }
        return middleVec;
    }
};
```




