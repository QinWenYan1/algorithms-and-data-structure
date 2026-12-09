# 完全二叉树的节点个数 — count nodes

- **题目（LeetCode 222）**： [🔗 题目](https://leetcode.cn/problems/count-complete-tree-nodes/description/)  
- **难度**：中等
- **解析 / 学习链接**： 
    - [🧠 文字解析（代码随想录）](https://programmercarl.com/0222.%E5%AE%8C%E5%85%A8%E4%BA%8C%E5%8F%89%E6%A0%91%E7%9A%84%E8%8A%82%E7%82%B9%E4%B8%AA%E6%95%B0.html#%E7%AE%97%E6%B3%95%E5%85%AC%E5%BC%80%E8%AF%BE)
    - [🎥 视频讲解（代码随想录）](https://bilibili.com/video/BV1eW4y1B7pD/)

---

**前置性质：完全二叉树**
- **只有最后一层可能不满，除最后一层外**，上面所有层都必须达到最大节点数（第 $k$ 层有 $2^{k-1}$ 个节点，根节点为第 1 层）
- **最后一层的节点可以不满，但必须全部集中在左侧**

![alt text](images/2.png)

**核心思路**
**满子树公式剪枝法（分治递归）**：利用完全二叉树的任意子树仍为完全二叉树的性质，从当前节点分别沿**最左侧**与**最右侧**一路向下统计深度。

- **为什么只测最左和最右深度？** 在完全二叉树中，一旦 `leftDepth == rightDepth`，当前子树必定是**满二叉树**，直接套公式 $2^h - 1$ 一步算出节点数，无需再遍历内部节点
- **非满时怎么处理？** 递归统计 `1 + 左子树节点数 + 右子树节点数`，由于完全二叉树最后一层节点靠左集中，左右子树中至少有一侧是满二叉树，会被迅速剪枝
![alt text](images/3.png)

**关键点**
1. **两侧外沿等深 $\iff$ 满二叉树**
   - 完全二叉树中间不会出现“空洞”，因此最左深度等于最右深度时，最后一层必然排满
   - 反例：普通二叉树若只有左右两条等长斜链，虽然 `leftDepth == rightDepth`，但内部缺失大量节点，不能套用此结论

2. **位运算公式 `(2 << leftDepth) - 1`**
   - 代码对应：`leftDepth` 统计的是根往下走的边数（单节点时为 `0`，满 2 层时为 `1`），此时树高 $h = \text{leftDepth} + 1$
   - 节点总数 $2^h - 1 = 2^{\text{leftDepth} + 1} - 1$，等价于 `(2 << leftDepth) - 1`（如 `leftDepth = 1` 时 `2 << 1 = 4`，`4 - 1 = 3`）

3. **分治不会退化为 $O(n)$ 遍历**
   - 当 `leftDepth != rightDepth` 拆分为左右子树递归时，最后一层的“断点”只可能落在左子树或右子树其中一边
   - 另一侧必然是满二叉树，在下一层直接命中公式返回，因此递归深度方向上每层至多只继续展开一条分支

4. **空树与单节点自然覆盖**
   - 空树由 `if (!root) return 0;` 拦截
   - 单节点时两轮 `while` 均不执行，`leftDepth == rightDepth == 0`，返回 `(2 << 0) - 1 = 1`，无需单独判叶子

**复杂度分析**
| 指标 | 复杂度 | 说明 |
| --- | --- | --- |
| 时间 | **$O(\log^2 n)$** | 完全二叉树高度为 $O(\log n)$；每层分治必有一侧满树剪枝，最多递归 $O(\log n)$ 层，每层沿左右边界求深度耗时 $O(\log n)$ |
| 空间 | **$O(\log n)$** | 递归调用栈深度等于树高，完全二叉树严格平衡，栈深为 $\lfloor \log_2 n \rfloor + 1$ |

**易错提醒**
- ⚠️ **位运算优先级漏加括号**：`-` 的优先级高于 `<<`，写成 `2 << leftDepth - 1` 会被解析为 `2 << (leftDepth - 1)`，在 `leftDepth == 0` 时触发负移位未定义行为（UB）且其余情况全部 WA，必须写成 `(2 << leftDepth) - 1`
- ⚠️ **深度起点与移位基数不匹配**：`leftDepth` 从 `0` 开始计数（不包含当前根节点）时，移位基数必须是 `2`（或 `1 << (leftDepth + 1)`）；若误写成 `(1 << leftDepth) - 1`，单节点会误返回 `0`
- ⚠️ **脱离完全二叉树前提滥用**：`leftDepth == rightDepth` 判满仅适用于完全二叉树，普通二叉树仍需老老实实 $O(n)$ 遍历全部节点

**记忆口诀**
*左右沿边测深度，相等满树公式出；二左移深再减一，不等分治剪半树。*

---

```cpp
class Solution {
public:
    int countNodes(TreeNode* root) {
        if (!root) return 0;

        // 阶段1: 分别沿最左侧、最右侧向下探测深度（从 0 起算，记录边数）
        TreeNode* left = root->left;
        TreeNode* right = root->right;
        size_t leftDepth = 0, rightDepth = 0;

        while (right) {
            right = right->right;
            ++rightDepth;
        }

        while (left) {
            left = left->left;
            ++leftDepth;
        }

        // 阶段2: 左右深度相等说明当前子树是满二叉树，直接用公式 O(1) 剪枝返回
        // ⚠️ 必须加括号：'-' 优先级高于 '<<'；(2 << leftDepth) 等价于 2^(leftDepth + 1)
        if (leftDepth == rightDepth)
            return (2 << leftDepth) - 1;

        // 阶段3: 非满子树则分治递归，左右子树中必有一侧为满二叉树并在下层直接返回
        return 1 + countNodes(root->left) + countNodes(root->right);
    }
};
```
