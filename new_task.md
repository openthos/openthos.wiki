## 一些值得尝试实现的大小想法
欢迎有兴趣的各位参与来开发,这是你实现的!

- 改进[openthos wiki文档](https://github.com/openthos/openthos/wiki/Home-zh_CN),让大家更容易使用和开发openthos
- 让各种你想用的Android开源软件(https://f-droid.org/ 中有各种开源的android app信息)能够在OTO中运行
- 发现各种openthos中的bug(不可避免的存在),告知开发人员,甚至自己尝试修复
- 程序最大化后，标题栏自动隐藏，鼠标到达顶部时自动显示（准备本月底前完成）
- 状态栏可以自动隐藏（准备本月底前完成）
- 支持调整分辨率,用户可自行调整（准备本月底前完成）
- 支持android-6.0 (multiwin已经有雏形了)
- 实现全屏模式, 尤其是对于视频类的应用，很多时候都需要全屏模式显示
- 支持屏保，以及相关的动画和图片
- 支持换屏幕背景，而且支持幻灯片式的背景（每个特定时间换图片）
- 复制粘贴的手感要同桌面的一致，不能依旧是手机的触摸模式
- 支持通用的复制粘贴（不仅只是文字，也包括各类对象的复制粘贴） -- 这个有难度
- 支持各类快捷键，用户还可以进行定制
- 各个应用除了能相应鼠标外，也能响应键盘（包括回车按下，tab/shift+tab跳控件等）
- 用户可以挑选自己的themes，themes可动态切换（窗口标题、按钮、框，状态栏、开始菜单等的显示特色）
- 支持一个应用可以打开多个实例（至少是某些应用，例如terminal类）
- alt+tab当停止到带有多个实例的小窗口时，可以展开，对于正在运行的窗口，可以动态看到运行状态的动画效果（这个有难度）
- 支持Linux版的android studio，实现本地桌面开发
- 支持Linux版的WPS
- 支持Linux版的看视频程序
- 支持Linux版的firefox, chrome browser
- 对于重要应用支持框选、右键等
- 支持多显示器的扩展模式
- 实现linux app和android app的数据交换,可以相互拷贝粘贴
- 安装工具 实现双击即可安装到硬盘或U盘.
- 任务栏有线及WIFI图标间的切换


## 一些可以作为本科/研究生课题的想法
- android/linux交互/IO访问性能动态分析
- android/linux不同版本间交互/IO访问性能动态分析
- android/linux长期运行性能下降原因分析与改进
- android/linux多窗口支持机制研究
- android/linux资源泄露异常分析
- android/linux支持库升级辅助分析与工具实现
- Linux kernel多核性能优化
- 基于android/linux系统运行状态的用户行为分析/用户行为识别/
- android/linux GUI apps协同运行机制研究
  - 难点/创新点
    - linux app<-->android app的数据信息共享,进程间调用的机制, 即能否跨系统(linux与app)实现数据共享,能否跨系统实现activity的调用 没有看到有类似的Project或论文提过. 有难度, 有挑战
    - linux app == android app,即 linux app意识不到它运行在android环境中,需要在android环境中提供一个完整的GUI运行环境
目前做了一部分工作,但有很大的改进空间
     - 如果做了1, 2, 如何分析和优化其效率? 能否扩展到跨机器. 更偏研究了. 需要了解各种IPC, data share, RPC, distributed data share机制, 足以做博士课题了

- android/linux多模态交互融合技术研究
  - 难点/创新点
    - 触屏方式与键鼠方式的操作等价性研究: 能否在openthos中建立一个触屏方式的交互模型,键鼠方式的交互模型
    - 分析二者在控制流和数据流上的等价关系, 并在openthos上建立基于键鼠方式的操作框架, 可以代替触屏方式
    - 键鼠方式的IO操作优化研究: 建立触屏方式的IO交互效率模型,键鼠方式的IO交互效率模型, 分析二者在完成特定任务的上的执行效率,提出效率优化的方法与手段.提出分析IO交互效率的分析方法与工具.

- 基于android/linux系统运行状态的应用程序行为
- 分析crash和性能下降的自动测试系统