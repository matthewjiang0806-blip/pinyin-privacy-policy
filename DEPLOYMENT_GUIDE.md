# 🚀 GitHub Pages 隐私政策部署指南

## 📋 快速部署步骤

### 1. 创建GitHub仓库
1. 访问 [GitHub.com](https://github.com) 并登录
2. 点击右上角 "+" 号，选择 "New repository"
3. 仓库名称填写：`pinyin-privacy-policy`
4. 描述填写：`拼音学习助手应用隐私政策页面`
5. 选择 "Public"（公开）
6. 勾选 "Add a README file"
7. 点击 "Create repository"

### 2. 上传文件
1. 在新建的仓库中，点击 "uploading an existing file"
2. 将以下文件拖拽上传：
   - `index.html`
   - `styles.css`
   - `README.md`
3. 在提交信息中填写：`Initial commit: 添加隐私政策页面`
4. 点击 "Commit changes"

### 3. 启用GitHub Pages
1. 进入仓库设置：点击 "Settings" 标签
2. 左侧菜单找到 "Pages"
3. 在 "Source" 部分选择 "Deploy from a branch"
4. 分支选择 "main"，文件夹选择 "/ (root)"
5. 点击 "Save"

### 4. 等待部署
- GitHub Pages 需要几分钟时间部署
- 部署完成后，您会看到绿色的成功提示
- 您的隐私政策将在以下地址可用：
  ```
  https://[您的GitHub用户名].github.io/pinyin-privacy-policy/
  ```

## 🔧 自定义设置

### 修改仓库名称
如果您想使用不同的仓库名称，请将上述步骤中的 `pinyin-privacy-policy` 替换为您想要的名称。

### 修改联系信息
在 `index.html` 文件中找到以下部分并修改：
```html
<p><strong>📧 邮箱</strong>: matthewjiang0806@gmail.com</p>
<p><strong>👨‍💻 开发者</strong>: 拼音学习助手开发团队</p>
```

## 📱 在Google Play中使用

### 隐私政策URL
在Google Play Console中填写隐私政策时，使用：
```
https://[您的GitHub用户名].github.io/pinyin-privacy-policy/
```

### 示例
如果您的GitHub用户名是 `mjmandarin`，那么URL就是：
```
https://mjmandarin.github.io/pinyin-privacy-policy/
```

## 🔄 更新隐私政策

### 方法1：通过GitHub网页
1. 在仓库中点击要修改的文件
2. 点击编辑按钮（铅笔图标）
3. 修改内容后提交更改

### 方法2：通过Git命令
```bash
git clone https://github.com/[用户名]/pinyin-privacy-policy.git
cd pinyin-privacy-policy
# 修改文件
git add .
git commit -m "更新隐私政策内容"
git push origin main
```

## ✅ 验证部署

### 检查要点
1. 页面能正常访问
2. 样式正确显示
3. 内容完整无误
4. 移动端适配良好

### 测试链接
在部署完成后，请测试以下链接：
- 主页：`https://[用户名].github.io/pinyin-privacy-policy/`
- 直接访问：`https://[用户名].github.io/pinyin-privacy-policy/index.html`

## 🆘 常见问题

### Q: 页面显示404错误
A: 检查仓库名称是否正确，确保GitHub Pages已启用

### Q: 样式没有加载
A: 确保 `styles.css` 文件已上传，且路径正确

### Q: 部署后内容没有更新
A: 等待几分钟，GitHub Pages需要时间同步

### Q: 如何删除仓库
A: 在仓库设置中找到 "Danger Zone"，点击 "Delete this repository"

## 📞 技术支持

如果在部署过程中遇到问题，可以：
1. 查看GitHub Pages官方文档
2. 检查GitHub状态页面
3. 联系GitHub支持

---

**注意**：请确保将上述所有 `[用户名]` 替换为您的实际GitHub用户名！
