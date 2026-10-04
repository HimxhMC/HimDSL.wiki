# 安装与快速开始 / Installation & Quick Start

## 前置条件 / Prerequisites

在安装 HimDSL 之前，请确认你的服务器满足以下条件。首先，服务端必须是基于 Bukkit 的实现：Spigot、Paper、Purpur、Folia（部分兼容）等均可。我们强烈推荐使用 **Paper 1.16.5 或更新版本**，因为 HimDSL 使用 `Bukkit.getTPS()` 与 `Player.getPing()` 等 Paper 独有的 API 来读取服务器状态，在纯 Spigot 环境下这些函数会返回默认值而不会报错。其次，服务器必须运行在 Java 17 或更高版本上（具体版本取决于你的服务端），这一点与绝大多数现代插件相同。最后，服务器应当分配足够的内存以支持 ANTLR 解析器——一般 2GB 以上即可，脚本数量很多时建议 4GB 以上。

Before installing HimDSL, make sure your server meets the following requirements. First, the server must be a Bukkit-based implementation: Spigot, Paper, Purpur, or Folia (partially compatible) all work. We strongly recommend **Paper 1.16.5 or newer**, because HimDSL relies on Paper-only APIs such as `Bukkit.getTPS()` and `Player.getPing()` to read server status; on plain Spigot these functions fall back to default values without error. Second, the server must run on Java 17 or later (the exact version depends on your server software), the same as most modern plugins. Finally, the server should have enough memory for the ANTLR parser — 2 GB or more is generally sufficient, and 4 GB or more is recommended when you have many scripts.

---

## 安装插件 / Installing the Plugin

安装 HimDSL 的过程与安装任何其他 Bukkit 插件完全一致。第一步，从发布渠道下载最新版本的 `HimDSL-x.y.z.jar`。第二步，将该文件放入服务器的 `plugins/` 目录。第三步，重启服务器（使用 `/reload` 通常不够，因为 HimDSL 在 `onEnable` 阶段注册了事件监听器和 GUI 监听器，热重载可能导致重复注册）。重启过程中，你应当能在控制台看到 `[HimDSL] HimDSL enabled.` 这条日志，同时 `plugins/HimDSL/` 数据目录会被自动创建。

Installing HimDSL is exactly like installing any other Bukkit plugin. First, download the latest `HimDSL-x.y.z.jar` from the release channel. Second, place it into the server's `plugins/` directory. Third, restart the server (a `/reload` is usually not enough, because HimDSL registers event and GUI listeners during `onEnable`, and hot-reloading may cause duplicate registrations). During startup you should see `[HimDSL] HimDSL enabled.` in the console, and the `plugins/HimDSL/` data folder will be created automatically.

---

## 首次启动 / First Launch

服务器启动完成后，请查看 `plugins/HimDSL/` 目录。初次安装后该目录通常是空的，但 HimDSL 会在后续运行中向其中写入若干内容。所有脚本文件都必须放在此目录（或其子目录）下，插件会拒绝执行目录之外的文件——这是一条安全边界，用于防止服务器管理员误将系统文件当作脚本加载。此外，`/himdsl run` 命令的第一个参数是**相对于该数据目录的路径**，例如 `scripts/hello.himdsl`，而非绝对路径。

After startup completes, look inside `plugins/HimDSL/`. On a fresh install the folder is usually empty, but HimDSL will write content into it as it runs. All scripts must live in this directory (or its subdirectories); the plugin refuses to execute files outside it — a safety boundary that prevents administrators from accidentally loading system files as scripts. Moreover, the first argument of `/himdsl run` is a path **relative to this data folder**, e.g. `scripts/hello.himdsl`, not an absolute path.

---

## 数据目录结构 / Data Folder Layout

一个典型的 HimDSL 数据目录在运行一段时间后会长成下面这样。顶层是若干 `.himdsl` 脚本文件，例如 `hello.himdsl`；同时可能存在 `onServerLoad.himdsl` 与 `onServerShutdown.himdsl` 两个特殊文件，前者在服务器启动完成后自动执行，后者在插件卸载或服务器关闭时自动执行（详见后文"自动执行脚本"一节）。你还可以自由创建子目录，例如 `scripts/`、`events/`、`gui/`，用于归类不同类型的脚本；`/himdsl run` 命令接受带子目录的相对路径。

A typical HimDSL data folder looks like this after some use. At the top level live several `.himdsl` files, such as `hello.himdsl`, plus possibly two special files named `onServerLoad.himdsl` and `onServerShutdown.himdsl` — the former runs automatically after the server has fully started, the latter on plugin unload or server shutdown (see "Auto-run Scripts" below). You may freely create subdirectories such as `scripts/`, `events/`, `gui/` to organize different kinds of scripts; `/himdsl run` accepts relative paths including subdirectories.

```
plugins/HimDSL/
├── hello.himdsl
├── onServerLoad.himdsl
├── onServerShutdown.himdsl
├── scripts/
│   └── farm_timer.himdsl
├── events/
│   └── join_welcome.himdsl
└── gui/
    └── shop.himdsl
```

---

## 编写第一个脚本 / Writing Your First Script

在 `plugins/HimDSL/` 下新建一个文件 `hello.himdsl`，内容如下。这个脚本定义了一个 `main` 函数（HimDSL 的入口约定），并在其中以控制台身份执行 `/say Hello, HimDSL!`，于是所有在线玩家都会看到这条广播。注意 HimDSL 的语句以分号结尾，注释用 `//` 或 `/* */`，与 Java 完全一致。

Create a new file `hello.himdsl` under `plugins/HimDSL/` with the following content. This script defines a `main` function (the entry point convention of HimDSL) and, inside it, executes `/say Hello, HimDSL!` as the console, so every online player sees the broadcast. Note that HimDSL statements end with semicolons and comments use `//` or `/* */`, exactly like Java.

```himdsl
int main() {
    runcmd("CONSOLE", "say Hello, HimDSL!");
}
```

`runcmd` 是 HimDSL 内置的命令派发函数，第一个参数是执行者（`"CONSOLE"` 表示控制台，或玩家名表示以该玩家身份执行），第二个参数是要执行的命令（不带前导斜杠）。这段代码不需要任何 `import` 或前置声明，因为 `runcmd` 是内置函数，插件启动时就已经注册好了。

`runcmd` is a built-in HimDSL function for dispatching commands. Its first argument is the executor (`"CONSOLE"` for the console, or a player name to execute as that player), and its second argument is the command to run (without a leading slash). This snippet needs no `import` or forward declaration, because `runcmd` is a built-in function already registered when the plugin starts.

---

## 编译并运行 / Compile and Run

在服务器控制台或以 OP 身份在游戏内执行下面的两条命令。第一条命令只做语法检查，不会执行任何逻辑；第二条命令会真正解析并运行脚本。

Run the following two commands from the server console, or in-game as an operator. The first command only performs a syntax check and does not execute any logic; the second parses and actually runs the script.

```
/himdsl compile hello.himdsl
/himdsl run hello.himdsl
```

如果一切正常，你会在控制台看到 `§a编译通过！` 与 `§a执行完成。` 两条成功提示，游戏内的所有玩家会收到 `Hello, HimDSL!` 广播。如果脚本有语法错误，`compile` 命令会返回带有行号与列号的错误信息，你可以据此定位问题并修复，然后重新执行 `compile`。运行阶段出现的错误（例如某个玩家不存在、某个字段拼错）不会让服务器崩溃，插件会捕获异常并打印堆栈到日志。

If everything is fine, you will see the success messages `§a编译通过！` (compile passed) and `§a执行完成。` (execution completed) in the console, and every online player receives the `Hello, HimDSL!` broadcast. If the script has syntax errors, the `compile` command returns an error message with line and column numbers, which you can use to locate and fix the problem, then run `compile` again. Runtime errors (a missing player, a misspelled field, etc.) will not crash the server; the plugin catches the exception and prints the stack trace to the log.

---

## 命令详解 / Command Reference

`/himdsl` 命令目前包含三个子命令。`compile <相对路径>` 用于语法检查，只解析不执行，非常适合在部署前验证脚本。`run <相对路径> [参数...]` 用于执行脚本，`[参数...]` 会按顺序传入 `main` 函数——这要求你的 `main` 函数声明的形参个数与提供的参数个数一致，否则会报"未找到与参数个数匹配的 main 函数"。`debug <on|off|codeon|codeoff>` 用于控制调试行为：`on` / `off` 开关详细日志，`codeon` / `codeoff` 开关"运行前打印脚本内容"，二者可以独立开关。

The `/himdsl` command currently has three subcommands. `compile <relative-path>` performs a syntax check only — parse but do not execute — ideal for verifying a script before deployment. `run <relative-path> [args...]` executes the script; `[args...]` are passed to the `main` function in order, which requires that the number of parameters declared in `main` matches the number of arguments supplied, otherwise you get "no main function matches the argument count". `debug <on|off|codeon|codeoff>` controls debugging behavior: `on` / `off` toggles verbose logging, `codeon` / `codeoff` toggles "print script content before each run"; the two switches are independent.

请注意，命令的参数是**相对路径**，基于 `plugins/HimDSL/` 目录解析。插件会调用 `getCanonicalPath()` 校验目标文件确实位于数据目录内，任何试图用 `../` 逃逸的路径都会被拒绝。此外，该命令未配置权限节点（`plugin.yml` 中未声明 `permission`），因此默认任何能执行命令的玩家都能触发它。生产环境建议通过权限管理插件（LuckPerms 等）限制其使用范围，或至少在 `server.properties` 里将 `/himdsl` 加入 `permissions` 相关的白名单。

Note that the command's argument is a **relative path** resolved against `plugins/HimDSL/`. The plugin calls `getCanonicalPath()` to verify that the target file is inside the data folder; any path attempting to escape via `../` is rejected. In addition, the command has no permission node declared (no `permission` in `plugin.yml`), so by default any player who can execute commands can trigger it. In production it is recommended to restrict its usage via a permissions plugin (LuckPerms, etc.), or at least whitelist `/himdsl` in `server.properties`.

---

## 调试模式 / Debug Mode

在开发复杂脚本时，打开调试模式会大幅提升效率。执行 `/himdsl debug on` 后，插件会在解析、函数收集、`main` 执行等关键阶段向控制台输出大量日志，帮助你观察运行流程。执行 `/himdsl debug codeon` 后，每次 `run` 之前插件都会把脚本内容完整打印到控制台，方便你对照日志分析行为。这两项开关在服务器重启后会重置为关闭状态，不会持久化；如果你希望每次启动都默认打开，可以在 `onServerLoad.himdsl` 里调用相应的机制——不过目前 HimDSL 尚未暴露用于切换调试开关的脚本函数，只能通过命令控制。

Debug mode greatly speeds up development of complex scripts. After `/himdsl debug on`, the plugin prints extensive logs at key stages — parsing, function collection, `main` execution — so you can observe the flow. After `/himdsl debug codeon`, each `run` prints the full script content to the console before executing, handy for cross-referencing behavior with logs. Both switches reset to off on server restart and are not persisted. If you want them enabled by default each startup, you could try hooking in `onServerLoad.himdsl` — but HimDSL does not currently expose a script-level function to toggle them, so they remain command-only.

---

## 自动执行脚本 / Auto-run Scripts

HimDSL 内置了两个约定的自动执行入口，只要你在数据目录下创建对应名字的文件，插件就会在适当的时机自动执行它们，无需任何命令。第一个是 `onServerLoad.himdsl`，它在 `ServerLoadEvent` 触发时运行——也就是所有插件都已启用、所有世界都已加载、玩家可能已经连接之后。这个时机最适合做全局初始化：注册事件监听、启动定时任务、加载配置数据。第二个是 `onServerShutdown.himdsl`，它在插件 `onDisable` 时运行，也就是服务器关闭或插件卸载前。适合做清理工作：保存状态、通知玩家、注销定时任务。

HimDSL ships with two convention-based auto-run entries. As long as you create a file with the corresponding name inside the data folder, the plugin runs it at the right moment — no command needed. The first is `onServerLoad.himdsl`, executed when `ServerLoadEvent` fires — after all plugins are enabled, all worlds loaded, and players may already be connected. This is the ideal moment for global initialization: registering event listeners, starting scheduled tasks, loading configuration data. The second is `onServerShutdown.himdsl`, executed during the plugin's `onDisable` — just before server shutdown or plugin unload. It suits cleanup work: saving state, notifying players, cancelling scheduled tasks.

这两个脚本的执行是"静默"的：成功时不输出额外日志（除非 `DEBUG_MODE` 打开），失败时只向日志写入一条警告，不会中断服务器生命周期。因此即使你的初始化脚本存在 bug，服务器也不会因为 HimDSL 而启动失败。这一点对生产环境很友好，但同时也意味着你**必须**主动查看日志，才能发现自动脚本中的错误。

These two scripts run "silently": on success no extra log is printed (unless `DEBUG_MODE` is on), and on failure only a warning is written to the log without interrupting the server lifecycle. So even if your initialization script has bugs, the server won't fail to start because of HimDSL. This is friendly for production, but it also means you **must** actively read the logs to catch errors in auto-run scripts.

下面是一个简单的 `onServerLoad.himdsl` 示例，它在服务器加载完成后向控制台广播一条欢迎消息，并向所有在线玩家发放一次提示。

Here is a simple `onServerLoad.himdsl` example that broadcasts a welcome message to the console after the server loads, and sends a notice to all online players.

```himdsl
int main() {
    runcmd("CONSOLE", "say [HimDSL] 服务器加载完成，欢迎回来！");
    runcmd("CONSOLE", "title @a title {\"text\":\"欢迎\"}");
}
```

---

## 常见问题 / Troubleshooting

**问题一：脚本执行报"文件不存在"。** 通常是因为路径写错了。请确认路径相对于 `plugins/HimDSL/`，并注意大小写敏感。可以用 `/himdsl compile <路径>` 先验证文件存在。

**问题二：报"文件路径必须在插件目录内"。** 说明路径逃逸到了数据目录之外。HimDSL 不允许加载外部文件，请把脚本移到数据目录下。

**问题三：命令没有任何反应。** 检查是否有权限管理插件拦截了 `/himdsl`。如果没有权限问题，看看控制台日志是否有 HimDSL 的相关输出。

**问题四：控制台没有 "HimDSL enabled." 日志。** 说明插件没有正确加载。请确认 jar 文件放在 `plugins/` 下、服务器版本与插件兼容、Java 版本符合要求。查看 `logs/latest.log` 是否有类加载错误。

**问题五：自动脚本没有执行。** 确认文件名拼写完全一致（`onServerLoad.himdsl`，区分大小写），文件确实位于数据目录顶层。然后打开 `/himdsl debug on` 并重启服务器，观察日志中是否有 "执行静默脚本" 的提示。

**Q1: "File not found" when running a script.** Usually a wrong path. Ensure it is relative to `plugins/HimDSL/`, mind case sensitivity, and use `/himdsl compile <path>` to verify existence first.

**Q2: "File path must be inside the plugin directory".** The path escaped the data folder. HimDSL refuses to load external files; move the script inside the data folder.

**Q3: The command does nothing.** Check whether a permissions plugin is intercepting `/himdsl`. If not, inspect the console log for HimDSL output.

**Q4: No "HimDSL enabled." in console.** The plugin did not load. Verify the jar is in `plugins/`, the server version is compatible, and the Java version meets requirements. Check `logs/latest.log` for class-loading errors.

**Q5: Auto-run scripts did not execute.** Confirm the filename is exactly correct (`onServerLoad.himdsl`, case-sensitive) and located at the top level of the data folder. Then enable `/himdsl debug on` and restart; look for "执行静默脚本" hints in the log.

---

## 下一步 / Next Steps

现在你已经完成安装、跑通了第一个脚本、了解了命令与调试方式。接下来请翻到 **[第一个脚本 / First-Script]**，我们将带你编写一个比 `Hello World` 更有意义的脚本——从选择器获取玩家、读取属性、执行条件分支，逐步熟悉 HimDSL 的核心语法。

You have now installed HimDSL, run your first script, and learned the command and debugging basics. Next, turn to **[第一个脚本 / First-Script]**, where we write a script more meaningful than `Hello World` — fetching a player via selectors, reading attributes, and branching on conditions, gradually getting familiar with the core syntax of HimDSL.

---