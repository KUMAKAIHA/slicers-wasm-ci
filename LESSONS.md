# BambuStudio Web — 关键教训与实现机制

本文档是从 24,000 行排查记录中提炼的核心结论。

## 一、闭源插件的真实机制（最重要）

BambuStudio 开源代码通过 `dlopen` + `dlsym` 按名字查找 `libbambu_networking.so`：

```cpp
// src/slic3r/Utils/NetworkAgent.cpp
network_agent = create_agent_ptr(log_dir);
```

替代方案（slicers.wasm 采用）：链接期用 `-Wl,--wrap=dlopen,--wrap=dlsym,--wrap=dlclose`
拦截符号解析，用自实现的 44 个 `bambu_network_*` 接口替代闭源插件。

```cmake
# browser-build/CMakeLists.txt:612
-Wl,--wrap=dlopen,--wrap=dlsym,--wrap=dlclose
```

```cpp
// lan_printer_agent.cpp:414
void *__wrap_dlopen(const char *path, int flags) {
    if (path && ends_with(path, "/libbambu_networking.so")) return &g_agent_handle;
    return __real_dlopen(path, flags);
}
```

**关键事实：**
- 闭源插件 `libbambu_networking.so` 是 **x86-64 ELF**，无法在 wasm 中加载
- 插件本身支持多实例（`create_agent` 返回独立句柄，130 个 API 首参为 `void* agent`）
- 但 BambuStudio 前端只创建一个 agent（单例）
- 所以"每访客独立登录"需每用户一进程，或自写服务直调插件

## 二、为什么不要自研 DOM 后端

| 错误做法 | 正确做法 |
|---|---|
| 在 wxWidgets 外面写独立 DOM 后端 | 改 wxWidgets 源码树（`wxwidgets-web/edits/` + patch）|
| 结果：sizer/AUI/GetClientSize 全要自己接 | 结果：`libwx_wasmunivu_aui.a` 直接产出 |

自研 3215 行 wxport 后遇到：105 个顶层窗口导致 `gl_walk` 递归爆炸、AUI 布局错位、
帧循环卡死。这些在官方方案中都不存在。

## 三、构建陷阱

### phase-compile.sh 必须按 mtime 判断

```bash
# 错误：对象存在就跳过，改了源码也不重编
[ -f "$obj" ] && return 0

# 正确
if [ -f "$obj" ] && [ "$obj" -nt "$src" ]; then return 0; fi
```

### emsdk.py 下载有缺陷

node 包 31MB 下 15 分钟只完成 29%，但 curl 直接下载 5 秒完成。
解法：手动下载到 `downloads/` 再用 emsdk 安装。

### zlib 端口 `IncompleteRead`

````bash
mkdir -p /opt/b3dcache/ports
curl -sL -o /opt/b3dcache/ports/zlib-1.3.2.tar.gz \
  https://github.com/madler/zlib/archive/refs/tags/v1.3.2.tar.gz
# build.sh 的 run() 里加挂载
-v /opt/b3dcache/ports:/emsdk/upstream/emscripten/cache/emscripten/cache/ports
````

## 四、部署限制

| 平台 | 限制 | 我们的产物 | 结论 |
|---|---|---|---|
| CF Pages | 单文件 25 MiB | wasm 62MB / data 370MB | ❌ 需用 R2 |
| CF R2 | 免费 10GB + **出站免费** | 432MB | ✅ 推荐 |
| GitHub Pages | 仓库建议 ≤1GB | 432MB | ✅ 可行 |

## 五、账号与安全

boolean3d 的架构：
```
[浏览器 wasm]  is_user_login 恒 false，不碰账号
      ↓
[boolean3d.com]  Supabase 账号（第三方托管）
      ↓
[helper 程序]  家庭网络，凭据 0o600，只出站
      ↓  MQTT 8883 / FTPS 990 / SSDP
[打印机]  LAN Only + Developer Mode
```

**凭据永不出现在 wasm 或服务器静态文件里。**

## 六、产物实测

```
bambustudio.wasm    62 MB
bambustudio.data   370 MB
bambustudio.js     1.2 MB
bambustudio.html   2.7 KB
构建时间           53 分钟 / 8 核
```

## 七、当前路线

- 仓库：`KUMAKAIHA/slicers-wasm-ci`（fork 自 `boolean3d/slicers.wasm`）
- 构建：GitHub Actions，`cron: 0 18 * * *` 每日自动
- 上游更新时自动重建，实现"拓竹更新后自动跟进"