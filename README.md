# 八年级地理 · 农业专题 · 生态智慧农业探究作业

## 项目名称
任务一：自然密码——探究燕子窠自然条件对茶叶种植的影响

## 文件说明

```text
package.json               Node 项目配置
server.js                  本地/Render 启动服务
README.md                  项目说明
CODEX_PROMPT.md            给 CODEX 继续修改时使用的说明
DEPLOY_RENDER_FREE.md      Render 免费部署步骤
/data/submissions.json     学生提交记录预留文件
/public/index.html         正式网页入口
/public/standalone.html    单文件静态网页备份，可直接双击打开
```

## 本地运行

```bash
npm install
npm start
```

浏览器打开：

```text
http://localhost:3000
```

## 教师端

网页内含学生端与教师端切换。教师端口令：

```text
tea123
```

## 当前评分设置

- 第1题：从图文材料中筛选茶树生长自然条件证据，每个有效自然条件 2 分，最高 12 分。
- 第2题：影响匹配题，按题内规则计分。
- 第3题：小结表达题，提交后显示参考答案和反馈。

## 注意

`public/standalone.html` 是纯静态预览版，适合直接双击打开；`public/index.html` 是项目正式入口，适合部署到 Render 或通过 Node 服务运行。


## 本次修复
- 第1题提交后显示本题得分和标准答案。
- 第3题提交后按“地形、气候、土壤”关键词判分，出现一个关键词得2分，共6分，并显示标准答案。


更新说明：提交反馈页和教师端学生个人得分已统一读取学生端三题实时得分，提交第3题后会自动同步最终总分。
