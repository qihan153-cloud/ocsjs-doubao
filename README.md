<img width="2559" height="1439" alt="image" src="https://github.com/user-attachments/assets/67665ff8-d42c-4d38-bb50-2d128ff14bb9" /><div align="center">

<div style="padding:8px;border-radius:100%;background:white;width:124px;height:124px">
<img src="docs/logo.png" width=124 height=124  >
</div>

# OCS 网课助手

> OCS (Online Course Script) 网课刷课脚本，帮助大学生解决网课难题

![GitHub Repo stars](https://img.shields.io/github/stars/ocsjs/ocsjs)
![npm](https://img.shields.io/npm/v/ocsjs?color=red)
![NPM](https://img.shields.io/npm/l/ocsjs)
![今日安装](https://img.shields.io/badge/dynamic/json?color=orange&label=今日安装&query=$.data.today_install&url=https://scriptcat.org/api/v2/scripts/367)
![总共安装](https://img.shields.io/badge/dynamic/json?color=red&label=总共安装&query=$.data.total_install&url=https://scriptcat.org/api/v2/scripts/367)

</div>
 
<div align="center">

## 官网及教程 [https://docs.ocsjs.com](https://docs.ocsjs.com)

</div>新用户按下面的流程操作即可，适用于 Windows 10/11 的 64 位电脑。

1．准备 OCS

浏览器中安装并启用脚本管理器和 OCS，确认 OCS 能在课程页面正常显示。

2．下载并解压题库

下载 [题库便携版](C:/Users/ASUS/Documents/Codex/2026-12-02/files-mentioned-by-the-user-codex-2/outputs/题库-便携版.zip)，解压到例如 H:\题库。

保留整个文件夹，不要在压缩包内直接运行，也不要只复制 EXE。无需安装 Python，无需修改 JSON。

3．准备豆包 CLI

如果电脑已经安装豆包 CLI，可以跳过安装步骤。

如果没有：
- 安装 Node.js 18 或以上版本，保留默认的 npm 和 PATH 选项。
- 双击题库文件夹中的 setup-doubao.cmd。
- 等待下载和安装完成。
这里需要的是 豆包 CLI，仅安装普通豆包桌面软件还不够。

4．登录并检查豆包

双击 login-doubao.cmd：
- 等待二维码图片自动打开。
- 使用豆包手机 App 扫码，并在手机上确认。
- 等待命令窗口提示登录完成。
然后双击 check-doubao.cmd，检查程序路径和登录状态。如果该 Windows 账号已经登录过豆包 CLI，通常可以直接检查，无需再次扫码。

5．启动题库并连接 OCS

双击 start.cmd，保持窗口开启。

在浏览器打开：

http://127.0.0.1:8765/config

复制页面中的全部内容，粘贴到：

OCS → 全局设置 → 题库配置 → 自定义题库

保存后回到课程页面，重新查询题目。每台电脑都要使用自己生成的配置，不能照搬其他人的配置。

6．确认可以使用

正常查询顺序是：

本地题库 → 未命中时调用豆包 → 保存成功回答

第一次调用豆包可能较慢；提示“仍在查询”时，稍后重新搜题即可。选择题需要 OCS 同时传入题干和选项。

以后每次使用，只需：
1. 运行 start.cmd。
2. 打开课程页面使用 OCS。
3. 用完后关闭题库窗口，或运行 stop.cmd。
豆包一般不需要每天重新登录。若连接失败，先运行 check-doubao.cmd 检查。
