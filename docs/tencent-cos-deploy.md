# 腾讯云 COS 备用发布

[发布工作流](../.github/workflows/deploy-tencent-cos.yml) 只上传构建目录 dist 的内容。默认关闭。

1. 准备专用静态站点存储桶，核对目标地域、访问策略和费用。给部署账号分配所需的最小权限。
2. 在 GitHub Actions 的仓库 Secrets 中配置工作流引用的 COS_SECRET_ID、COS_SECRET_KEY、COS_BUCKET 和 COS_REGION。不要把值写进配置文件或日志。
3. 在仓库 Variables 中设置 ENABLE_TENCENT_COS 为 true。通过 Actions 手动运行 Deploy To Tencent COS，或推送到 main。
4. 检查首页、脚本和海报是否正常加载。上传会覆盖同名文件，旧文件需要另行核对和清理。

停用时将 ENABLE_TENCENT_COS 改为 false。此操作不会撤下已经发布的内容。
