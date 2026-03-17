# Quick-Align - 蛋白质序列比对工具

## 工具简介

Quick-Align 是一个专为生物信息学研究设计的蛋白质序列比对分析工具。它使用 Smith-Waterman 局部比对算法，能够快速、准确地分析蛋白质突变体序列，自动识别和标注突变位点，并生成可视化的比对报告。

---

## 核心功能

### 1. 多序列比对
- **支持 FASTA 格式**：输入模板序列和多个突变体序列
- **Smith-Waterman 算法**：采用局部比对算法，处理插入、缺失和替换
- **自动识别突变**：自动识别突变位点，包括替换（substitution）、插入（insertion）和缺失（deletion）

### 2. 突变位点分析
- **突变汇总表**：清晰展示每个突变体的突变数量和具体位点
- **颜色编码系统**：
  - 每个不同的突变位点使用独特的颜色
  - 相同的突变位点在不同序列中使用相同的颜色
  - 10种预设颜色池，确保视觉区分度
- **共有突变识别**：自动标记所有突变体共有的突变位点（● 标记）
- **频繁突变识别**：标记超过50%突变体包含的突变位点（◐ 标记）

### 3. 可视化比对展示
- **双序列对比视图**：模板序列 vs 突变体序列的并排展示
- **突变位点高亮**：突变残基使用颜色、背景色和边框突出显示
- **Gap 显示**：插入和缺失位点用灰色标记
- **鼠标悬停提示**：鼠标悬停在突变残基上显示详细信息（位点、野生型→突变型）

### 4. 智能复制功能
- **格式选项**：
  - **带颜色格式**：保留所有颜色和格式，适合粘贴到 Word、PowerPoint、邮件等富文本编辑器
  - **纯文本格式**：仅复制字符，适合粘贴到记事本、代码编辑器等纯文本环境
- **灵活复制方式**：
  - 单个序列复制：复制单个突变体的比对结果
  - 全部序列复制：一次性复制所有突变体的比对结果
- **格式化输出**：
  - FASTA 格式标题：`>序列名-突变标签`
  - 突变标签带 "/" 分隔：如 `G25E/E138D`
  - 序列中保留突变颜色标注

---

## 使用场景

### 场景 1：蛋白质工程研究
研究人员通过定向进化或理性设计获得多个突变体，需要：
- 快速比对所有突变体序列
- 识别共有突变和独特突变
- 分析突变模式与功能的关系

**解决方案**：输入所有序列，工具自动生成汇总表和可视化比对，帮助快速定位关键突变位点。

### 场景 2：药物靶点突变分析
药物研发过程中，靶点蛋白可能出现多种突变，需要：
- 系统分析不同突变对蛋白序列的影响
- 找出高频突变位点
- 为结构生物学研究提供序列参考

**解决方案**：使用工具的共有突变和频繁突变识别功能，快速发现关键的耐药突变位点。

### 场景 3：进化分析
比较同源蛋白的序列差异，需要：
- 识别保守位点和可变位点
- 分析进化过程中的突变积累
- 为系统发育分析提供数据

**解决方案**：通过颜色编码系统，直观展示序列差异，识别进化保守性和变异性。

### 场景 4：实验报告生成
需要向合作者或审稿人展示序列比对结果：
- 生成专业的可视化报告
- 在演示文稿中使用彩色标注
- 保持数据的一致性和准确性

**解决方案**：使用带格式复制功能，直接粘贴到 PPT 或报告中，保留所有颜色标注。

---

## 使用步骤

### 第一步：输入序列
1. 在"序列输入"文本框中输入 FASTA 格式的序列
2. 格式要求：
   ```
   >模板序列名
   MASTPFKFQLKTINGKSFTVEGEGEGNSHEGSHKGKYVCTSGKLPMSWAALGTSFGYGMKYYTKYPSGLKNWFHEVMPEGFTYDRHIQYKGDGSIHAKHQHFMKNGTYHNIVEFTGQDFKENSPVLTGDMNVSLPNEVQHIPRDDGVECPVTLLYPLLSDKSKCVEAHQNTICKPLHNQPAPDVPYHWIRKQYTQSKDDTEERDHICQSETLEAHL
   >突变体1
   MASTPFKFQLKTINGKSFTVEGEEEGNSHEGSHKGKYVCTSGKLPMSWAALGTSFGYGMKYYTKYPSGLKNWFHEVMPEGFTYDRHIQYKGDGSIHAKHQHFMKNGTYHNIVEFTGQDFKENSPVLTGDMNVSLPNDVQHIPRDDGVECPVTLLYPLLSDKSKCVEAHQNTICKPLHNQPAPDVPYHWIRKQYTQSKDDTEERDHICQSETLEAHL
   >突变体2
   MASTPFKFQLKTINGKSFTVEGEEEGNSHEGSHKGKYVCTSGKLPMSWAALGTSFGYGMKYYTKYPSGLKNWFHEVMPEGFTYDRHIQYKGDGSIHAKHQHFMKNGTYHNIVEFTGQDFKENSPVLTGDMNVSLPNDVQHIPRDDGVECPVTLLYPLLSDKSKCVEAHQNTICKPLHNQPAPDVPYHWIRKQYTQSKDDTEERDHICQSETLEAHL
   ```

### 第二步：选择模板
1. 点击"解析序列"按钮
2. 在弹出的模板选择器中选择哪个序列作为参考模板
3. 其他序列将作为突变体进行比对

### 第三步：开始比对
1. 点击"开始比对"按钮
2. 工具自动执行 Smith-Waterman 比对
3. 生成突变位点汇总表和可视化比对结果

### 第四步：查看和分析结果
1. **突变位点汇总表**：
   - 查看每个突变体的突变数量
   - 查看具体的突变位点（带颜色标注）
   - 识别共有突变（● 标记）和频繁突变（◐ 标记）

2. **序列比对可视化**：
   - 查看模板与突变体的并排对比
   - 鼠标悬停查看突变详情
   - 突变位点颜色高亮显示

### 第五步：复制结果
1. 选择复制格式：
   - **带颜色格式**：适合 Word/PPT
   - **纯文本格式**：适合记事本
2. 点击"复制"按钮复制单个序列
3. 或点击"复制所有突变体"复制全部结果
4. 粘贴到目标应用程序中

---

## 技术特性

### 算法
- **Smith-Waterman 局部比对算法**
- **仿射空位罚分（Affine Gap Penalty）**：
  - Gap 打开惩罚：-3
  - Gap 延伸惩罚：-1
- **评分矩阵**：简化 BLOSUM62 矩阵
  - 匹配：+2
  - 不匹配：-1

### 性能优化
- **Float32Array 存储评分矩阵**：减少内存占用
- **高效回溯算法**：快速生成比对结果
- **增量颜色映射**：只在首次遇到突变时计算颜色

### 兼容性
- **浏览器支持**：Chrome、Firefox、Safari、Edge
- **剪贴板 API**：支持现代 Clipboard API，兼容旧版 `document.execCommand`
- **响应式设计**：支持桌面和移动设备

---

## 输出格式说明

### 突变标签格式
- **替换突变**：`野生型残基+位置+突变残基`，如 `G25E`、`E138D`
- **缺失突变**：`野生型残基+位置-`，如 `K150-`
- **插入突变**：`-位置+插入残基`，如 `-151A`

### 汇总表示例
| 突变体 | 突变数 | 突变位点 |
|---------|---------|----------|
| mStayGold-E138D | 1 | E138D ● |
| mStayGold-G25E/E138D | 2 | G25E / E138D ● ◐ |

### 复制输出示例
**带颜色格式**（粘贴到 Word）：
```
>mStayGold-G25E/E138D
MASTPFKFQLKTINGKSFTVEGEEEGNSHEGSHKGKYVCTSGKLPMSWAALGTSFGYGMKYYTKYPSGLKNWFHEVMPEGFTYDRHIQYKGDGSIHAKHQHFMKNGTYHNIVEFTGQDFKENSPVLTGDMNVSLPNDVQHIPRDDGVECPVTLLYPLLSDKSKCVEAHQNTICKPLHNQPAPDVPYHWIRKQYTQSKDDTEERDHICQSETLEAHL
```
其中 `G25E` 和 `E138D` 会有不同的颜色标注。

**纯文本格式**（粘贴到记事本）：
```
>mStayGold-G25E/E138D
MASTPFKFQLKTINGKSFTVEGEEEGNSHEGSHKGKYVCTSGKLPMSWAALGTSFGYGMKYYTKYPSGLKNWFHEVMPEGFTYDRHIQYKGDGSIHAKHQHFMKNGTYHNIVEFTGQDFKENSPVLTGDMNVSLPNDVQHIPRDDGVECPVTLLYPLLSDKSKCVEAHQNTICKPLHNQPAPDVPYHWIRKQYTQSKDDTEERDHICQSETLEAHL
```
纯字符，无任何格式。

---

## 注意事项

1. **序列格式**：确保输入的序列是标准的 FASTA 格式，每条序列以 `>` 开头
2. **序列质量**：输入序列应为有效的氨基酸序列（20种标准氨基酸）
3. **模板选择**：选择合适的模板对比对结果影响很大，建议选择野生型序列作为模板
4. **浏览器兼容**：使用现代浏览器以获得最佳体验
5. **剪贴板权限**：某些浏览器可能需要用户授权才能访问剪贴板

---

## 版本信息
- **当前版本**：v2.0
- **更新日期**：2026年
- **开发者**：Ivy Yao

---

## 常见问题

**Q: 工具支持多少条序列？**
A: 理论上没有限制，但建议不超过50条以保持良好的性能。

**Q: 支持哪些字符？**
A: 支持20种标准氨基酸单字母代码：ACDEFGHIKLMNPQRSTVWY

**Q: 可以处理DNA/RNA序列吗？**
A: 当前版本专为蛋白质序列设计，DNA/RNA序列可能无法正确分析。

**Q: 比对结果准确吗？**
A: Smith-Waterman 算法是生物信息学中最常用的局部比对算法之一，准确度高。但对于复杂情况，建议结合专业软件验证。

**Q: 颜色可以自定义吗？**
A: 当前版本使用10种预设颜色，未来版本可能支持自定义颜色方案。
