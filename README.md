# SETUNA2 — civetcat1314 fork（参考图增强版）

> 本仓库 fork 自 [tylearymf/SETUNA2](https://github.com/tylearymf/SETUNA2)。
> 当前开发分支：`feature/reference-image-enhancements`（基于 `master`）。
> 迭代目标：在原截图工具基础上，增强「参考图」的打开、缩放与焦点查看能力。

## 本次迭代功能（v3.5）

| # | 功能 | 状态 |
|---|------|------|
| 1 | 拖拽图片到「截取」按钮区域，直接打开为悬浮参考图 | 已实现 |
| 2 | 右键菜单新增「打开参考图」（默认打开系统「图片」文件夹） | 已实现 |
| 3 | 图片边界变形框：四角拖拽等比缩放；四边拖拽自由变形（外框任意比例、图片保持比例适配，留白填 `#717171`） | 已实现 |
| 4 | 「焦点缩放」：边框不变，以鼠标为焦点在框内缩放；缩小补灰 `#717171` | 已实现 |
| 5 | 图片右键菜单「焦点缩放」下方新增「恢复原图大小」：恢复 1:1 像素尺寸与原始比例 | 已实现 |

完整需求与已确认的 9 项细节见 Obsidian 笔记：`setuna V3.5 需求迭代.md`。

## 开发初始化

- **运行环境**：Windows 10 14393+，.NET Framework 4.7。
- **编辑器**：VSCode（C# 扩展）或 Visual Studio。
- **构建平台**：先切到 **x86**，按 F5 启动一次工程（详见 `初始配置.txt`）。
- **命令行构建**（可选）：
  ```
  msbuild SETUNA.sln /p:Configuration=Debug /p:Platform=x86
  ```
- **分支策略**：`master` 保持与上游同步，功能开发在 `feature/*` 分支进行，完成后合并。

> 以下代码为上游 README 原文。

---

# 免责声明
- [官方网站](http://www.clearunit.com/clearup/setuna2)（地址已挂）
- 官方已不再维护该软件，本人基于[tylearymf/SETUNA2](https://github.com/tylearymf/SETUNA2) 这个开源仓库让ai修改了代码，如有侵权请联系删除！

---
## V3.5 版本修改的内容说明【这个版本完全是我自己根据需求让AI改的】
具体内容可以看目录下的CHANGELOG.md 文档

新增功能
- 拖拽图片到「截取」按钮打开（Mainform.Designer.cs / Mainform.cs）
  - button1 开启 AllowDrop；图片扩展名白名单过滤（png/jpg/jpeg/bmp/gif/webp/svg/psd/ico/tga/tif/tiff）；
  - 松手后复用 ScrapBook.AddDragImageFileName 逐张生成悬浮参考图，非图片文件忽略。
    
- 右键菜单「打开参考图」（Mainform.cs）
  - 加在主窗体与托盘共用的 setunaIconMenu 上，两处都显示；
  - OpenFileDialog 默认打开系统「图片」文件夹，只列图片格式。
    
- 图片边界变形框（ScrapBase.cs）
  - 四角拖拽：等比缩放，锚定对角，10%~200%；非等比框先收回等比再缩放；
  - 四边拖拽：只改单边，外框宽高比任意（内区最小 24px），锚定对边；
  - 图片在框内等比适配（contain）居中，留白填 #717171；透明背景选项开启时留白走透明键；
  - 手柄 8 个（四角 + 四边中点），光标 ↖↘/↗↙/↕/↔。
    
- 「焦点缩放」（ScrapBase.cs / Mainform.cs）
  - 图片右键菜单进入；滚轮向上放大、向下缩小，每格 1.2 倍，范围 10%~1000%；
  - 以鼠标位置为缩放中心，窗口边框尺寸不变；缩小后不足区域填 #717171；
  - 鼠标处 6px 纯红焦点圆点；鼠标移出图片窗口自动退出并保留当前显示比例（不写缓存，重开恢复 100%）；
  - 期间禁用窗口拖动与变形框；通过 IMessageFilter 拦截 WM_MOUSEWHEEL。
    
- 「恢复原图大小」（ScrapBase.cs / Mainform.cs）
  - 位于图片右键菜单「焦点缩放」下方；退出焦点缩放视图并清除自由变形，恢复原图像素尺寸（1:1、原比例），左上角位置不变。
 

## 介绍
A best screenshot small tool (support high dpi screenshots) 

一款好用的截图小工具（支持高分屏截图）

---

![效果图1](壁纸示例图/示例1.png)
![效果图2](壁纸示例图/示例2.png)
![效果图3](壁纸示例图/示例3.png)

---

## 版本说明
- **SETUNA 3.x 版本的运行要求**（持续更新）([最新版 3.x 下载链接](https://github.com/tylearymf/SETUNA2/releases))
  
  - Windows 10 14393 及以上
  
    - ###### 查看Win10系统版本：设置 -> 系统 -> 关于 -> Windows 规格详情页里的 操作系统版本
  
  - 安装 .Net Framework 4.7 组件
- **SETUNA 2.x 版本的运行要求**（停止维护）([最后一版 2.x 下载链接](https://github.com/tylearymf/SETUNA2/releases/tag/2.6.0))
  
  - 安装 .Net Framework 2.0 组件

**注意：**

- 如果系统不达要求的，**可以尝试使用 3.x 版本**，如果出现 **截图时屏幕会被缩小** 问题，那只能用回 2.x 版本.
- 3.x 的版本缓存格式变更了，所以如果之前使用的时 2.x 截取了一些图片的，可以通过保存到本地，再通过 3.x 粘贴出来。
- 如遇 **截图模糊**，请尝试打开 **杂项设置** -> **截图背景** -> **穿透截图**

---

## 功能说明
- 支持多台不同DPI显示器

  - ###### 如果是 **2.x** 版本，请前往 选项 -> 显示器DPI设置 中手动设置显示器的 DPI。

- 支持电脑重启后继续显示之前未关闭的截图（保留截图信息：位置、样式、层级）

- 支持配置开机启动、支持配置截图始终置顶

  - ###### 配置方法：选项- > 常规 -> 其他

- 点击任务栏程序图标激活一次所有截图 ，让其置顶

- 支持快捷键隐藏、显示所有截图

  - ###### 配置方法：选项 -> 截图设置
  
- 支持显示全屏十字光标

  - ###### 配置方法：选项 -> 杂项设置 -> 全屏十字光标样式

- 支持在截图中保留鼠标的显示

  - ###### 配置方法：选项 -> 杂项设置 -> 其他 -> 在截图中保留鼠标

- 支持显示放大镜以更准确的截取图片

  - ###### 配置方法：选项 -> 杂项设置 -> 其他 -> 显示放大镜

- 支持从网站上图片拖拽创建截图

  - ###### 从网站拖拽图片到某个截图中会自动创建截图（该功能需要联网，因为需要下载对应的网站图片）
  
- 支持从图片格式 **JPEG**、**PNG**、**PSD** 、**GIF**、**BMP**、**ICO**、**TIFF**、**WEBP**、**SVG**、**TGA**、**SVG** 中创建截图

---

## 目前已知问题
- 前往 [Projects](https://github.com/tylearymf/SETUNA2/projects/1) 标签查看

---

## 后续要加的功能
- 前往 [Projects](https://github.com/tylearymf/SETUNA2/projects/1) 标签查看

---

## 引用
- [JosePineiro/WebP-wrapper](https://github.com/JosePineiro/WebP-wrapper)
