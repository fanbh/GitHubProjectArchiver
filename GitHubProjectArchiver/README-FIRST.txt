使用说明

GitHub 项目离线保存器 v1.0.0  
Windows 10/11 64 位 · 绿色便携 · 无需安装

============================================================

1. 这是什么

输入一个公开 GitHub 项目的网址，软件会把它保存成一个可以在浏览器中离线浏览的文件夹，重点包括：

1. 项目当前主页：仓库简介、Star/Fork 数、根目录文件列表、README（含图片）。
2. Releases 页面：最新 Release 的完整 Assets 列表，以及当前页显示的历史 Releases。
3. 最新 Release 的全部 Assets 文件：下载到本地 assets/ 文件夹，并在网页中提供本地下载链接。
4. 原始 HTML 存档：GitHub 原始页面会另存在 source/，便于追溯。

离线首页中的 Releases 标签会打开本地的 releases.html，不需要联网。

============================================================

2. 开始使用

1. 将整个 GitHubProjectArchiver 文件夹解压到任意位置（例如 D:\Tools\）。
   - 不要只把 exe 单独拿出来：_internal 是程序运行所需的组件，必须和 exe 放在同一个文件夹里。
   - 这是绿色版，不需要安装，也不会写注册表。
2. 双击 GitHubProjectArchiver.exe。
3. 在 GitHub 项目地址 中输入类似下面的地址：
   - https://github.com/BurntSushi/ripgrep
   - https://github.com/microsoft/vscode
   - 也支持直接输入 owner/repo
   - 额外路径（如 /tree/main、/releases、.git）会自动忽略。
4. 在 保存位置 中选择一个文件夹，或直接修改输入框里的路径。
   - 默认是 文档\GitHub离线归档。
   - 每次抓取会在该目录下新建一个独立项目文件夹，不会覆盖上一次。
5. 点击 开始抓取。界面会实时显示进度和日志。
   - 抓取过程中可以点击 取消抓取；已经下载完成的内容会保留，并尽量生成可浏览的部分页面。
6. 完成后点击 打开首页，或到保存目录中双击 index.html。
   - 点击顶部的 Releases 标签可以进入 releases.html。
   - 在 Releases 页面中，Assets 文件会直接链接到本地 assets/ 目录。

> 首次运行如果 Windows SmartScreen 提示“未知发布者”，这是未签名程序的正常提示。
> 请先校验压缩包的 SHA-256，再选择“更多信息 → 仍要运行”。

============================================================

3. 保存出来的目录

text
<保存位置>\<owner>_<repo>_<时间戳>\
├─ index.html          项目主页（离线版）
├─ releases.html       Releases 页面（离线版）
├─ assets\             最新 Release 的 Assets 文件
├─ media\              页面中保存的头像、README 图片等
├─ source\             GitHub 原始 HTML 快照
│  ├─ repository.html
│  ├─ releases.html
│  ├─ latest-release.html
│  └─ latest-assets.html
├─ data\archive.json   结构化归档数据（便于二次处理）
├─ archiver.log        本次抓取日志
├─ README.txt          归档说明
└─ FAILED.txt          仅在任务失败时出现


直接双击 index.html 即可浏览。页面的样式和脚本都内嵌在 HTML 中，
README 图片已经下载到本地；只有少量下载失败的图片或指向 GitHub 的链接需要联网。

============================================================

4. 抓取内容说明

- 项目主页：抓取 GitHub 服务端返回的仓库首页，提取仓库信息、根目录文件列表和 README 内容，并重新生成为稳定的离线网页。
- Releases：抓取 GitHub Releases 页面当前页显示的内容（通常为最新 10 个 Release），并生成 releases.html。
- 最新 Release 的 Assets：只下载最新一个 Release 的 Assets，全部保存到 assets/，并逐文件校验 GitHub 提供的 SHA-256。
- 历史 Release 的 Assets：不下载；历史 Release 的说明会保留，Assets 需要到 GitHub 查看。
- 源码包（Source code zip/tar.gz）：保留 GitHub 原始链接，不包含在归档中。本工具保存的是“项目页面 + Releases 页面”，不是 Git 仓库的源码克隆。
- 私有仓库：不支持匿名访问；请只使用公开项目。

============================================================

5. 网络与代理

- 软件会自动读取 Windows 系统代理设置，也支持常见的 HTTPS_PROXY / HTTP_PROXY 环境变量。
- 如果代理不可用，会自动尝试直连。
- 如果 GitHub 本身无法访问，请先确认浏览器能打开 GitHub；必要时开启系统的代理/VPN。
- 本工具不要求登录，不需要 GitHub Token。
- 下载 Assets 时，GitHub 可能会跳转到 objects.githubusercontent.com，这是正常的。

============================================================

6. 常见问题

Q：为什么 Releases 页面只有 10 个版本？  
A：这是 GitHub Releases 页面的当前页。更早的 Release 可以在页面底部的 GitHub 原始链接中查看。
软件会提示“这里保存的是当前页面的内容”。

Q：为什么有些 Assets 按钮显示“未下载”？  
A：网络中断、磁盘空间不足、文件被安全软件拦截或 GitHub 拒绝请求都可能导致下载失败。
页面会保留该文件的 GitHub 原始链接，可重试或手动下载。日志里有具体原因。

Q：页面能离线打开吗？  
A：可以。双击 index.html 即可，CSS/JS 已内嵌，图片已下载到 media/。
如果页面中某个图片下载失败，会回退为原始网络地址，这种情况下该图片需要联网。

Q：Assets 很大怎么办？  
A：工具会下载最新 Release 的全部 Assets，可能占用较大磁盘空间。
开始前可先看 Release 页面；抓取中可随时点击“取消抓取”，已下载的文件会保留，页面会标记未完成的文件。

Q：为什么杀毒软件拦截？  
A：exe 使用 PyInstaller 打包且没有商业代码签名，部分安全软件可能误报。
可以核对发布压缩包的 SHA-256；如仍被拦截，请将程序加入信任，或使用 Python 源码运行。

Q：可以把整个程序放到 U 盘吗？  
A：可以。保持 exe 与 _internal 文件夹完整即可。程序不依赖固定安装路径。
默认保存位置在“文档”下，可手动改到 U 盘。

Q：怎么卸载？  
A：直接删除程序文件夹即可，没有安装过程，也不会留下系统服务。

============================================================

7. 可选：命令行模式

适合批处理或调试：

powershell
.\GitHubProjectArchiver.exe --url https://github.com/owner/repo --output D:\GitHub归档
.\GitHubProjectArchiver.exe --url owner/repo --output D:\GitHub归档 --no-assets


- --no-assets：只抓页面，不下载 Assets。
- 窗口版 exe 没有控制台输出，结果目录里仍然会生成 archiver.log。
- 以普通方式双击 exe 会打开图形界面。

============================================================

8. 隐私与版权

- 程序只在本地运行，不上传任何数据，不需要账号。
- 归档内容来自公开的 GitHub 页面，版权归原项目作者所有，请遵守原项目的许可协议。
- 本工具与 GitHub, Inc. 没有关联；GitHub 是其所有者的商标。
