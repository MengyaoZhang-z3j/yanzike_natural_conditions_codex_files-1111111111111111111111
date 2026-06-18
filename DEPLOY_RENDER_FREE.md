# Render 免费部署步骤

## 1. 上传到 GitHub

把本项目中的所有文件上传到一个新的 GitHub 仓库。注意不要只上传压缩包，要上传解压后的文件和文件夹。

推荐结构：

```text
package.json
server.js
README.md
CODEX_PROMPT.md
DEPLOY_RENDER_FREE.md
data/submissions.json
public/index.html
public/standalone.html
```

## 2. Render 新建 Web Service

进入 Render 官网，新建 Web Service，连接你的 GitHub 仓库。

## 3. Render 填写设置

```text
Name: 可自己命名，例如 yanzike-natural-conditions
Root Directory: 留空
Environment: Node
Build Command: npm install
Start Command: npm start
```

## 4. 打开网页

部署完成后，Render 会生成一个网址。学生可以打开这个网址作答。

## 5. 教师端

网页顶部切换到教师端，输入口令：

```text
tea123
```

即可查看统计。

## 常见问题

### 打开是空白怎么办？

检查 GitHub 仓库里是否有：

```text
public/index.html
package.json
server.js
```

并确认 Render 的 Start Command 是：

```text
npm start
```

### Root Directory 填什么？

如果 package.json 就在仓库根目录，Root Directory 留空。
