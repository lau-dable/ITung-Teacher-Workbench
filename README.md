# ITung Teacher Workbench

面向教师个人的 Windows 离线教学工作台。集中管理学期、课程、学生档案、作业与成绩，教学数据保存在本机，无需注册账号。

## 下载

请前往 [Releases](https://github.com/lau-dable/ITung-Teacher-Workbench/releases) 下载 **Windows x64 便携版 v0.1.0**（ZIP），随包附有中文使用说明。

## 主要功能

- 学期、课程、学生及名单管理，支持 Excel 名单导入。
- 作业题目、提交记录、原件管理、客观题评分及人工核分。
- 作业成绩、课程总评与全局查询，支持 Excel/PDF 导出。
- 数据备份、恢复、回收站及受保护的数据维护。
- 统一工作台界面、四种外观主题与本地个性化设置。

## 快速开始

1. 将 ZIP 完整解压到计划长期使用的本地文件夹。
2. 双击 `ITung Teacher Workbench.exe`，按提示确认首次初始化。
3. 在软件中建立学期、课程和学生名单。

无需另外安装 Node.js 或 Python。软件未进行代码签名，Windows 可能显示未知发布者提示，请先核对下载来源及 SHA256。首次初始化后，不建议直接移动或重命名程序目录。

## 数据与隐私

软件离线运行。教学数据库及附件位于程序目录的 `Workspace/Data`，备份位于 `Workspace/Backups`，个人设置位于 `Workspace/Profile`。建议定期将备份复制到另一块物理磁盘。请勿将含教学数据的 `Workspace` 分享或上传。

本仓库用于发布软件和使用说明，不提供独立的开发源码仓库。第三方组件许可证随软件分发。