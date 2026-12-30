# 用 WzComparerR2 的 WzLib 读 WZ 文件（C#）

面向：想在自己的 C# 程序里解析冒险岛 `.wz`，不想重写解析器的人。

## 一、准备

引 `WzComparerR2.WzLib` 项目（或编译出的 DLL）。

```
WzComparerR2C#/WzComparerR2.WzLib/WzComparerR2.WzLib.csproj
TargetFrameworks: net462 / net6.0 / net8.0
依赖: System.Drawing.Common, System.Memory
```

.NET 6/8 在 Linux 上跑需要 `System.Drawing.Common` 的兼容包，或者只取 PNG 字节不实例化 `Bitmap`。

## 二、打开容器

WZ 有三种形态，入口不同：

```csharp
using WzComparerR2.WzLib;

var wz = new Wz_Structure();

string path = @"D:\mxd\Data\Base\Base.wz";
string ext  = Path.GetExtension(path).ToLowerInvariant();

if (ext == ".ms" || ext == ".mn")
{
    wz.LoadMsFile(path);                    // MS 容器（Snow2 + ChaCha20 加密）
}
else if (wz.IsKMST1125WzFormat(path))
{
    wz.LoadKMST1125DataWz(path);            // KMST1125 新格式（150 字节头 + 64 位哈希）
}
else
{
    wz.Load(path, useBaseWz: true);         // 常规 PKG1 / PKG2
}

Wz_Node root = wz.WzNode;                   // 根节点（一个 WZ 文件的目录树）
```

- `useBaseWz: true` 只在读 `Base.wz` 时需要（会启用版本/自动扩展文件探测）
- 同一个 `Wz_Structure` 可以 `Load` 多个文件，节点会挂到同一个根上
- 用完 `wz.Clear()` 释放

## 二·五、MS 容器（.ms / .mn）

除了 `.wz`，客户端还会把一部分资源打进 **MS 容器**：`.ms` / `.mn`。
它是自定义格式，内部用 **Snow2 变体 + ChaCha20** 加密，外面看是单个大文件。

**国服现版本（V230.1，2026-12 实测）就有**，不是海外服专属：

```
<客户端>/Data/Packs/
├── Packs.ini          内容: "Mob|0\r\nSkill|0\r\n"
├── Mob_00000.ms       427 MB
└── Skill_00000.ms     983 MB
```

`Packs.ini` 列出有哪些包（`类别|序号`）。所以按 `Packs.ini` 遍历、逐个 `LoadMsFile` 是最稳的做法。

### 加载

```csharp
var wz = new Wz_Structure();
wz.LoadMsFile(@"D:\mxd\Data\Packs\Base.ms");
```

`LoadMsFile` 内部会**自动按顺序尝试两个版本**，不需要你判断：

| 顺序 | 类 | 说明 |
|---|---|---|
| 1 | `Ms_File` | MS v1 |
| 2 | `Ms_FileV2` | MS v2（新） |

- 哪个成功用哪个（`file.ReadEntries()` → `file.GetDirTree(node)`）
- **两个都失败会抛 `AggregateException("Failed to load ms files.")`**，里面带两次失败的异常，务必捕获看原因

### 按 Packs.ini 自动加载（推荐）

```csharp
var wz = new Wz_Structure();
wz.Load(baseWzPath, true);                       // 先加载 Base.wz

string packsDir = Path.Combine(clientRoot, "Data", "Packs");
string ini = Path.Combine(packsDir, "Packs.ini");
if (File.Exists(ini))
{
    foreach (string line in File.ReadAllLines(ini))
    {
        string[] parts = line.Split('|');        // "Mob|0"
        if (parts.Length < 2) continue;

        string name = $"{parts[0]}_{int.Parse(parts[1]):D5}.ms";   // Mob_00000.ms
        string file = Path.Combine(packsDir, name);
        if (File.Exists(file))
            wz.LoadMsFile(file);
    }
}
```

### 与 WZ 混用

`LoadMsFile` 把目录树挂到**同一个** `WzStructure.WzNode` 上：

```csharp
var wz = new Wz_Structure();
wz.Load(@"D:\mxd\Data\Base\Base.wz", true);   // 常规 WZ
wz.LoadMsFile(@"D:\mxd\Data\Packs\Base.ms");  // MS 容器

Wz_Node root = wz.WzNode;                          // 两者合并后的根
var node = root.FindNodeByPath("Character/Accessory/01010000.img/info/icon", true);
```

**节点路径规则完全一致**，`FindNodeByPath`、`Nodes`、`GetValue<T>` 全都通用，不用为 MS 单独写一套。

### R2 的实际用法（KMST1125 数据包形态）

R2 主程序打开 `Base.wz` 时，如果检测到是 KMST1125 格式，会顺带把同级的 `Packs` 目录里所有 `.ms` / `.mn` 一起加载：

```csharp
if (wz.IsKMST1125WzFormat(wzFilePath))
{
    wz.LoadKMST1125DataWz(wzFilePath);

    if (Path.GetFileName(wzFilePath).Equals("Base.wz", StringComparison.OrdinalIgnoreCase))
    {
        string packsDir = Path.Combine(Path.GetDirectoryName(Path.GetDirectoryName(wzFilePath)), "Packs");
        if (Directory.Exists(packsDir))
        {
            foreach (var ext in new[] { ".ms", ".mn" })
                foreach (var msFile in Directory.GetFiles(packsDir, $"*{ext}"))
                    wz.LoadMsFile(msFile);
        }
    }
}
```

目录结构大致长这样：

```
Data/
├── Base/
│   └── Base.wz          ← KMST1125 格式（150 字节头 + 64 位哈希）
└── Packs/
    ├── Base.ms
    ├── Character.ms
    └── ...
```

### MS 的内部结构（需要底层时看）

```csharp
Ms_File file = new Ms_File(path, wz);
file.ReadEntries();

foreach (Ms_Entry entry in file.Entries)   // Ms_File.Entries
{
    Console.WriteLine($"{entry.Name}  size={entry.Size}");
}
```

- `Ms_Entry` 带 `Name` / `CheckSum` / `Flags` / `StartPos` / `Size` / `Key`
- 单个条目读出来是 `Ms_Image`，再走普通的 `Wz_Node` 那套 API

### 坑

| 坑 | 处理 |
|---|---|
| 只 `Load` 了 `Base.wz` 就找不到数据 | 新版客户端的数据在 `Packs/*.ms` 里，要额外 `LoadMsFile` |
| `AggregateException` | 说明 v1/v2 都不认；先确认文件确实是 `.ms` 而不是改了扩展名的 wz |
| 直接把 `.ms` 当 `.wz` 用 `Load()` | 会报 "The file is not a valid wz file" |
| 文件被占用 | `wz.Clear()` 会统一关闭 `ms_files` |

## 三、导航节点

```csharp
// 按路径找（斜杠分隔，可带 .img）
Wz_Node node = root.FindNodeByPath("Character/Accessory/01010000.img/info/icon", extractImage: true);

// 逐级走
Wz_Node info = root.FindNodeByPath("Character/Accessory/01010000.img", true)
                   .Nodes["info"];

// 遍历子节点
foreach (Wz_Node child in node.Nodes)
{
    Console.WriteLine($"{child.Text}  {child.Value?.GetType().Name}");
}
```

> **`extractImage: true` 很关键**：`.img` 是压缩块，不传 true 只能拿到 img 节点本身，看不到里面的属性。

### 常见 Value 类型

| 类型 | 含义 | 取值 |
|---|---|---|
| `int` / `short` / `long` | 数值 | `GetValue<int>(0)` |
| `string` | 字符串 | `GetValue<string>(null)` |
| `Wz_Vector` | 坐标（origin 等） | `node.GetValue<Wz_Vector>()` |
| `Wz_Png` | 画布 | 见第五节 |
| `Wz_Sound` / `Wz_Video` / `Wz_RawData` | 音视频/原始数据 | 各自提供导出方法 |
| `Wz_Uol` | UOL 指针 | 见第四节 |

取值 API：

```csharp
int    level  = node.GetValue<int>(0);         // 指定默认值
string name   = node.GetValue<string>(null);
string text   = node.Text;                      // 节点名
object raw    = node.Value;                     // 原始值
int    safe   = node.GetValueEx<int>(0);        // 扩展方法，类型不符时返回默认值
```

## 四、链接：UOL / `_outlink` / `_inlink` / `source`

WZ 里有四种「指向别处」，**不跟随就只能拿到指针，拿不到数据**。

```csharp
using WzComparerR2.Common;

// findNode：把路径解析成节点的回调（通常就是 root.FindNodeByPath(path, true)）
Wz_Node real = node.GetLinkedSourceNode(p => root.FindNodeByPath(p, true));
```

它内部按顺序判断：

| 形式 | 存在方式 | 解析基准 |
|---|---|---|
| `Wz_Uol` | 节点值是 `Wz_Uol` | 从父节点逐段走，`..` 上跳（`Wz_Uol.HandleUol`） |
| `source` | 子节点字符串 | WZ 根 |
| `_inlink` | 子节点字符串 | 所属 `.img` 内部 |
| `_outlink` | 子节点字符串 | WZ 根（可跨 img） |

只有 UOL 时可以手写：

```csharp
if (node.Value is Wz_Uol uol)
    node = uol.HandleUol(node);      // 解析失败返回 null，务必判空
```

典型场景：装备的 `icon` 是个壳，真画布在 `Character/Accessory/_Canvas/01010000.img/info/icon`，壳里带 `origin`。

## 五、画布取图

```csharp
var png = node.GetValue<Wz_Png>();
if (png != null)
{
    Bitmap bmp = png.ExtractPng();       // 需要 System.Drawing
    bmp.Save(@"D:\out\icon.png", ImageFormat.Png);
}
```

- 带 `_outlink` 的画布，先按第四节跟随到真节点再取
- `Wz_Png` 也有 `Width` / `Height` 属性，可以先判尺寸再决定要不要解码

## 六、完整示例：把某个目录下所有画布导出成 PNG

```csharp
using System;
using System.Drawing.Imaging;
using System.IO;
using WzComparerR2.WzLib;
using WzComparerR2.Common;

class Program
{
    static Wz_Structure wz;
    static Wz_Node root;

    static void Main()
    {
        wz = new Wz_Structure();
        wz.Load(@"D:\mxd\Data\Base\Base.wz", true);   // Base.wz 会带出整棵目录
        root = wz.WzNode;

        Dump("Character/Accessory/01010000.img/info", @"D:\out\01010000");
        wz.Clear();
    }

    static void Dump(string path, string outDir)
    {
        Directory.CreateDirectory(outDir);
        var node = root.FindNodeByPath(path, true);
        if (node == null) { Console.WriteLine("路径不存在: " + path); return; }

        foreach (var child in node.Nodes)
        {
            // 跟随 UOL / _outlink
            var real = child.GetLinkedSourceNode(p => root.FindNodeByPath(p, true)) ?? child;

            if (real.Value is Wz_Png png)
            {
                using var bmp = png.ExtractPng();
                bmp.Save(Path.Combine(outDir, child.Text + ".png"), ImageFormat.Png);
                Console.WriteLine($"{child.Text}  {png.Width}x{png.Height}");
            }
        }
    }
}
```

## 七、坑

| 坑 | 现象 | 处理 |
|---|---|---|
| 忘记 `extractImage: true` | 节点下有内容但 `Nodes.Count == 0` | `FindNodeByPath(path, true)` |
| 不跟随 `_outlink` | 拿到的是字符串路径，不是图 | `GetLinkedSourceNode` |
| `Base.wz` 只有几百字节 | 以为文件损坏 | 它是桩，真数据在 `Base_000.wz` 等同目录分卷；`Load` 会自动带出 |
| 大文件内存 | 60GB+ 客户端全加载会爆 | 只 `Load` 需要的 wz；`Wz_Structure` 支持按需加载 |
| UOL 成环 | 无限循环 | 自己加 visited 集合 + 深度上限 |
| 分卷 | `Mob/_Canvas/_Canvas_000.wz`、`_001` | 同目录全部 `Load` 进同一个 `Wz_Structure` |
| MS 容器没加载 | 新版客户端数据缺失 | `LoadMsFile` 逐个加载 `Packs/*.ms/.mn` |
| 关闭句柄 | 文件被占用/无法删除 | `wz.Clear()` |

## 八、和 R2 GUI 的关系

`WzComparerR2.WzLib` 是不带界面的纯解析库，R2 主程序（WPF）只是它的使用者。所以你不需要跑 GUI，控制台/服务里直接引这个库即可。

源码位置：

```
WzComparerR2C#/WzComparerR2.WzLib/       解析库
WzComparerR2C#/WzComparerR2.Common/      GetLinkedSourceNode 等扩展
WzComparerR2C#/WzComparerR2/             WPF 主程序（可参考用法）
```
