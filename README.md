# 基于 YOLO + 大模型的学生课堂行为智能检测系统

> 课堂行为多姿态识别 · DeepSeek / Qwen AI 学情分析 · Web 全栈架构 · 报告导出与权限管理

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/46e9da6d0cb9420a89e206ee15e4635f.png)
## ✨ 项目亮点
- 采用 **YOLOv13 + PyTorch** 构建课堂行为检测模型，结合人体姿态与动作特征，识别课堂上的典型学生行为状态。
- 接入 **DeepSeek、Qwen** 大语言模型，对检测结果做二次 AI 分析，输出课堂参与度、行为分布与学情建议。
- 前后端分离全栈架构：Vue3 构建可视化界面，SpringBoot 承担业务权限与数据管理，Flask 提供深度学习推理服务。
- 支持图片、视频、摄像头三种检测方式，并可批量上传图片集中推理，适配课后回看与实时巡课两类场景。
- 检测结果可一键导出 **PDF 报告**，便于教学复盘、留档与汇报；系统内置分级用户管理，记录按账号隔离。
- 界面支持个性化定制，可调整主题颜色、页面布局与组件尺寸，兼顾不同使用习惯与展示场景。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/67428626814e4552a2016a547047532a.png)
## 🔍 可识别行为类型
- 写字
- 听讲
- 看书
- 转头
- 站立
- 小组讨论
- （其他课堂行为可按场景扩展定制）

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f2fa2fc82ed64e9d823118132961477d.png)
## 📌 核心功能
### 多源检测
- ✅ 单张图片行为识别
- ✅ 批量图片上传与集中检测
- ✅ 本地视频文件逐帧分析
- ✅ 摄像头实时画面检测

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d7a543d0169045bb81b359f2fa69f4b2.png)
### AI 分析与报告
- ✅ 调用 DeepSeek / Qwen 生成行为解读与学情建议
- ✅ 检测结果可视化展示，标注行为类别与置信度
- ✅ 检测报告导出为 PDF

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/914765a5067d40ddba5e0d6f655466b3.png)
### 用户与权限管理
- ✅ 用户登录与身份区分
- ✅ 分账号管理检测记录
- ✅ 普通用户仅查看本人历史记录

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a4771ecdd77e45268c3fe50e8d850bdf.png)
### 界面个性化
- ✅ 主题颜色自定义
- ✅ 页面布局样式调整
- ✅ 组件显示大小调节

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/3ae566177e9245eba4eb29ad1a4b808d.png)
## 🛠 技术栈
| 层级 | 技术 |
|---|---|
| 前端 | Vue3、Element-Plus、TypeScript |
| 后端 | SpringBoot、MyBatis-Plus、Flask |
| 深度学习 | YOLOv13、PyTorch |
| 数据库 | MySQL |
| 视频处理 | FFmpeg |
| 大模型 | DeepSeek、Qwen |

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b2f858bf69a244069f906753af7682e5.png)
## 🧩 扩展定制方向
- ✅ 行为类别新增：玩手机、打瞌睡、举手、起立回答等
- ✅ 模型版本升级：YOLOv10 / v11 / v26 及轻量化改造
- ✅ 统计面板：行为占比图表、参与度趋势、班级对比
- ✅ 导出格式扩展：Excel 明细、图表报告
- ✅ 权限细化：教师、班主任、管理员多角色体系

---

**关键词**：课堂行为检测、YOLOv13 学生动作识别、DeepSeek Qwen 学情分析、Vue3 教学系统、PDF 行为报告、批量检测、Flask 推理服务、FFmpeg 视频处理
