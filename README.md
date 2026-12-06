<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="jie · Embedded systems, robotics and vision · 从代码到真实世界" src="./assets/header-light.svg" width="100%">
</picture>

<h3 align="center">Hi, I'm jie 👋</h3>

<p align="center">
  在嵌入式、视觉与运动控制之间探索，把想法做成能运行的作品。<br>
  <sub>Build things. Understand how they work. Share what you learn.</sub>
</p>

<p align="center">
  <a href="https://xiaoshuaijie.online"><strong>杰的小站</strong> ↗</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xiaoshuaijie?tab=repositories"><strong>全部项目</strong> ↗</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xiaoshuaijie/cmake"><strong>开发环境教程</strong> ↗</a>
</p>

## 关于我

你好，我是 **jie**。喜欢折腾单片机、相机和电机，也喜欢把开发中踩过的坑整理成别人能直接用上的记录。

- **嵌入式开发**：围绕 STM32，实践外设驱动、实时任务调度与设备通信。
- **视觉与控制**：从相机里的钢球位置，到控制器里的闭环反馈，再到电机的实际动作。
- **工具与分享**：整理 CMake 工程和调试工作流，让构建、下载与排查问题更顺手。

## 精选项目

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>01 · 从构建到调试</sub><br>
      <a href="https://github.com/xiaoshuaijie/cmake"><strong>STM32 CMake 开发环境教程 →</strong></a>
      <br><br>
      整理 STM32 工程在 CLion、VS Code 下的构建、下载与调试流程，覆盖 OpenOCD、J-Link、DAPLink、ST-Link 和 Ozone，帮初次配置也能顺利跑到断点调试。
      <br><br>
      <code>STM32</code> <code>CMake</code> <code>CLion</code> <code>VS Code</code> <code>OpenOCD</code> <code>Ozone</code>
    </td>
    <td width="50%" valign="top">
      <sub>02 · 让视觉参与控制</sub><br>
      <a href="https://github.com/xiaoshuaijie/STM32407ZGT6"><strong>STM32 平衡滚球控制系统 →</strong></a>
      <br><br>
      基于 STM32F407、FreeRTOS 与 LibXR，将视觉位置接收、PID 平衡控制、闭环步进电机驱动和 LCD 交互串成一条完整的反馈链路。
      <br><br>
      <code>C / C++</code> <code>STM32F407</code> <code>FreeRTOS</code> <code>LibXR</code> <code>PID</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>03 · 看清运动中的钢球</sub><br>
      <a href="https://github.com/xiaoshuaijie/yolo11_26_diansa"><strong>MaixCAM 钢球识别与跟踪 →</strong></a>
      <br><br>
      面向 MaixCAM 系列设备，结合 YOLO 检测、模板跟踪与图像增强，处理短暂漏检、光照变化和快速移动后的重定位，为控制端提供位置测量。
      <br><br>
      <code>Python</code> <code>MaixCAM</code> <code>YOLO</code> <code>NPU + CPU</code> <code>目标跟踪</code>
    </td>
    <td width="50%" valign="top">
      <sub>04 · 更多视觉实践</sub><br>
      <a href="https://github.com/xiaoshuaijie/maxican_25_diansai"><strong>MaixCAM Pro 电赛视觉代码 →</strong></a>
      <br><br>
      电子设计竞赛场景下基于 MaixCAM Pro 平台的端侧视觉实践，沉淀从图像识别到赛题落地的视觉代码实现。
      <br><br>
      <code>Python</code> <code>MaixCAM Pro</code> <code>端侧视觉</code>
    </td>
  </tr>
</table>

## 常用技术与工具

| 方向 | 常用技术与工具 | 实践场景 |
| :--- | :--- | :--- |
| **固件与控制** | `C / C++` `STM32` `FreeRTOS` `LibXR` `PID` | 外设驱动、实时任务调度、闭环运动控制 |
| **视觉与算法** | `Python` `MaixCAM` `YOLO` `模板匹配` | 端侧目标检测、抗遮挡跟踪与坐标输出 |
| **工程与构建** | `CMake` `Ninja` `STM32CubeMX` `Git` | 跨 IDE 工具链搭建与工程模板维护 |
| **烧录与调试** | `CLion` `VS Code` `OpenOCD` `J-Link` `ST-Link` `Ozone` | 硬件断点调试、多探针适配与问题定位 |

## GitHub 概览

<p align="center">
  <a href="https://github.com/xiaoshuaijie?tab=repositories">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=xiaoshuaijie&amp;rank_icon=percentile&amp;show_icons=true&amp;include_all_commits=true&amp;disable_animations=true&amp;theme=github_dark&amp;bg_color=0E1E23&amp;border_color=27464D&amp;title_color=70DFBA&amp;icon_color=70DFBA&amp;ring_color=70DFBA&amp;text_color=C9DDD9&amp;border_radius=12">
      <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=xiaoshuaijie&amp;rank_icon=percentile&amp;show_icons=true&amp;include_all_commits=true&amp;disable_animations=true&amp;theme=light_github&amp;bg_color=F2F7F5&amp;border_color=BDD3CB&amp;title_color=087C62&amp;icon_color=087C62&amp;ring_color=087C62&amp;text_color=264B45&amp;border_radius=12">
      <img alt="jie's GitHub 公开活动统计" src="https://github-stats-extended.vercel.app/api?username=xiaoshuaijie&amp;rank_icon=percentile&amp;show_icons=true&amp;include_all_commits=true&amp;disable_animations=true&amp;theme=light_github&amp;bg_color=F2F7F5&amp;border_color=BDD3CB&amp;title_color=087C62&amp;icon_color=087C62&amp;ring_color=087C62&amp;text_color=264B45&amp;border_radius=12" height="170">
    </picture>
  </a>
  &nbsp;
  <a href="https://github.com/xiaoshuaijie?tab=repositories">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=xiaoshuaijie&amp;layout=compact&amp;langs_count=6&amp;disable_animations=true&amp;theme=github_dark&amp;bg_color=0E1E23&amp;border_color=27464D&amp;title_color=70DFBA&amp;text_color=C9DDD9&amp;border_radius=12">
      <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=xiaoshuaijie&amp;layout=compact&amp;langs_count=6&amp;disable_animations=true&amp;theme=light_github&amp;bg_color=F2F7F5&amp;border_color=BDD3CB&amp;title_color=087C62&amp;text_color=264B45&amp;border_radius=12">
      <img alt="jie's 常用编程语言统计" src="https://github-stats-extended.vercel.app/api/top-langs/?username=xiaoshuaijie&amp;layout=compact&amp;langs_count=6&amp;disable_animations=true&amp;theme=light_github&amp;bg_color=F2F7F5&amp;border_color=BDD3CB&amp;title_color=087C62&amp;text_color=264B45&amp;border_radius=12" height="170">
    </picture>
  </a>
</p>

---

<p align="center">
  项目代码留在 GitHub，学习与折腾记录写在 <a href="https://xiaoshuaijie.online"><strong>杰的小站</strong> ↗</a>。<br>
  如果你也在做嵌入式、视觉或控制相关项目，欢迎到对应仓库的 Issues 交流思路与建议。<br><br>
  <sub>保持好奇，持续动手。 · Stay curious. Keep building.</sub>
</p>
