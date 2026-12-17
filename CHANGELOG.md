# 更新日志

本项目版本采用语义化版本（SemVer）。当前分支：`master`。

## [3.5.0] — v3.5 参考图增强与版本品牌化（2026-12-17）

### 新增功能

- **拖拽图片到「截取」按钮打开**（`Mainform.Designer.cs` / `Mainform.cs`）
  - `button1` 开启 `AllowDrop`；图片扩展名白名单过滤（png/jpg/jpeg/bmp/gif/webp/svg/psd/ico/tga/tif/tiff）；
  - 松手后复用 `ScrapBook.AddDragImageFileName` 逐张生成悬浮参考图，非图片文件忽略。
- **右键菜单「打开参考图」**（`Mainform.cs`）
  - 加在主窗体与托盘共用的 `setunaIconMenu` 上，两处都显示；
  - `OpenFileDialog` 默认打开系统「图片」文件夹，只列图片格式。
- **图片边界变形框**（`ScrapBase.cs`）
  - 四角拖拽：等比缩放，锚定对角，10%~200%；非等比框先收回等比再缩放；
  - 四边拖拽：只改单边，外框宽高比任意（内区最小 24px），锚定对边；
  - 图片在框内等比适配（contain）居中，留白填 `#717171`；透明背景选项开启时留白走透明键；
  - 手柄 8 个（四角 + 四边中点），光标 `↖↘`/`↗↙`/`↕`/`↔`。
- **「焦点缩放」**（`ScrapBase.cs` / `Mainform.cs`）
  - 图片右键菜单进入；滚轮向上放大、向下缩小，每格 1.2 倍，范围 10%~1000%；
  - 以鼠标位置为缩放中心，窗口边框尺寸不变；缩小后不足区域填 `#717171`；
  - 鼠标处 6px 纯红焦点圆点；鼠标移出图片窗口自动退出并保留当前显示比例（不写缓存，重开恢复 100%）；
  - 期间禁用窗口拖动与变形框；通过 `IMessageFilter` 拦截 `WM_MOUSEWHEEL`。
- **「恢复原图大小」**（`ScrapBase.cs` / `Mainform.cs`）
  - 位于图片右键菜单「焦点缩放」下方；退出焦点缩放视图并清除自由变形，恢复原图像素尺寸（1:1、原比例），左上角位置不变。

### 版本与品牌

- `Properties/AssemblyInfo.cs`：`AssemblyVersion` `3.0.0.6` → `3.5.0.0`，`AssemblyInformationalVersion` `3.0` → `3.5`。
- 启动界面（`SplashForm.cs`）：版本文字改为 `SETUNA V3.5`。
- 项目地址（`URLUtils.NewURL`）：改为 `https://github.com/civetcat1314/SETUNA2-Pro`（启动界面地址与选项页链接共用；2026-12-17 仓库更名为 SETUNA2-Pro 后同步）。
- 选项 → 常规 → 信息（`OptionForm.cs`）：改为 `优化版本 By Civetcat1314  Version： 3.5.0.0`。

### 文档

- `README.md`：顶部 fork 说明、v3.5 功能状态表（1~5 已实现）、开发初始化与构建命令。
- `CHANGELOG.md`：新建本文件。

### 构建与验证

- 逐功能编译验证通过（x86 Debug，0 错误；仅余原项目自带 2 条警告）。
- 本机无 VS / .NET SDK，构建使用临时解压的 .NET SDK 10.0.100 + net47 引用程序集 + `E:\setuna3\tools\build.props`（未入库）；详见 Obsidian 笔记 `setuna V3.5 需求迭代.md` 的「构建环境」章节。
- 修复过构建环境引起的启动崩溃：`System.Resources.Extensions` 版本错配（bindingRedirect 4.0.0.0→4.0.1.0）+ 补齐 `System.Memory` 依赖链；仅影响本地临时构建，不涉及仓库代码。
- 用户实测：功能 ①②③ 已通过；③ 四边自由变形 / ④ 焦点缩放 / ⑤ 恢复原图大小 待实测。

### 已知行为（设计如此）

- 焦点缩放退出后保留当前缩放比例，再次进入从该比例继续；重开图片或重启恢复 100%。
- 自由变形后的外框尺寸不持久化（缓存只存图片 + 位置 + 样式）。
- 透明背景选项开启时，焦点缩放仍以 `#717171` 为底（走独立绘制分支）。
- 自由变形后若重新应用「边距样式」，窗口会按当前显示比例重置回等比框。
- 主窗体右键与托盘图标右键共用 `setunaIconMenu`，「打开参考图」两处都出现（已确认）。

## [fork 基线] - 2026-12-16

- 从上游 `tylearymf/SETUNA2` fork，基于 `master`（commit `794e956`）。
- 保留上游全部功能，开始在 `feature/*` 分支做参考图增强迭代。
