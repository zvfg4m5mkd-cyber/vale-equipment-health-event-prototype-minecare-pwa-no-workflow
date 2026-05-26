# 为什么这版去掉了 .github/workflows/deploy.yml？

上一个包的 workflow 文件本身语法没有明显问题，但 GitHub 对 `.github/workflows/*` 文件有额外安全限制。常见报错包括：

- `refusing to allow ... to create or update workflow without workflows permission`
- `workflow file cannot be committed`
- 通过网页上传、第三方 Git 客户端、GitHub App、fine-grained token 提交时失败

因此本包采用更稳的方式：

```text
GitHub Pages → Deploy from a branch → main /docs
```

这样 GitHub 只发布 `docs/` 里的静态文件，不需要提交 workflow，也不需要 Actions 权限。

## 设置步骤

1. 上传并提交整个项目。
2. 打开仓库 Settings。
3. 进入 Pages。
4. Source 选择 Deploy from a branch。
5. Branch 选择 main，Folder 选择 /docs。
6. Save。

如果之后你希望改回 GitHub Actions 部署，可以参考 `optional-workflow-not-active/deploy.yml.txt`，但需要确保提交者具备 workflow 权限。
