# 附录 4：主流编程语言开发环境与下载指南

> 这份附录面向刚开始学习计算机和软件工程的同学。目标不是让你把所有软件都装一遍，而是先分清楚 **语言、编译器/解释器、编辑器/IDE、包管理器** 分别是什么，再按课程需要选择合适的工具。

## 1. 先分清：到底需要下载什么

写代码通常会遇到四类东西：

| 类型 | 它负责什么 | 常见例子 |
|---|---|---|
| 编译器 / 解释器 / 运行时 | 真正把源代码变成机器能执行的内容，或负责运行代码 | MSVC、GCC、Clang、CPython、JDK、Node.js、.NET SDK |
| 编辑器 | 负责写代码，本身通常不等于编译器 | Visual Studio Code、Sublime Text |
| IDE（集成开发环境） | 把编辑、编译、调试、项目管理等集成在一起 | Visual Studio、IntelliJ IDEA、PyCharm、CLion |
| 包管理 / 构建工具 | 下载第三方库、管理依赖、构建项目 | pip、conda、Maven、Gradle、npm、Cargo、CMake |

**最常见的误区：安装了 VS Code，并不等于安装了 C++ 编译器。** VS Code 更像一个可扩展编辑器，写 C/C++ 还需要 MSVC、GCC 或 Clang 这样的工具链。

### 1.1 下载前先看自己的系统

Windows 新电脑绝大多数是 **x64（x86_64 / AMD64）**。少量 Windows on ARM 设备是 **ARM64**。下载页面同时出现 x86、x64、ARM64 时，不确定就先在“设置 → 系统 → 系统信息”查看“系统类型”。

### 1.2 新手下载软件的原则

1. **优先官网**，不要从来路不明的软件下载站下载开发工具。
2. 课程指定版本时，以老师要求为准。例如某门课要求 JDK 8，就不要因为官网有更新版本而擅自换版本。
3. 没有版本要求时，优先稳定版或 LTS（长期支持版）。
4. 能用普通用户安装就不要为了省事一直“以管理员身份运行”。
5. 安装完后最好在终端里用 `--version` 或 `-version` 检查是否真正安装成功。

---

## 2. C / C++

C/C++ 是软件工程和计算机专业最常见的入门语言之一。你至少需要一个 **编译器工具链**；IDE 可以按习惯选择。

### 2.1 Windows 首选：Visual Studio 2026 Community

- **包含内容**：Visual Studio IDE + MSVC 编译器 + 调试器 + Windows SDK。
- **适合**：课程作业、较完整的 C/C++ 项目、Windows 开发。
- **安装时建议勾选**：**“使用 C++ 的桌面开发”** 工作负载。
- 官网：<https://visualstudio.microsoft.com/downloads/>

如果你只安装了 Visual Studio，却没有勾选 C++ 工作负载，创建 C++ 项目时仍可能缺编译工具。

### 2.2 VS Code + C/C++ 工具链

VS Code 适合想自己理解编译环境、以后还要写 Python / Java / Web 的同学。

- VS Code：<https://code.visualstudio.com/Download>
- Microsoft C/C++ 扩展：<https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools>

但还必须二选一或多选一安装编译器：

#### 方案 A：MSYS2 + GCC / MinGW-w64

- MSYS2：<https://www.msys2.org/>
- MinGW-w64 官方说明：<https://www.mingw-w64.org/getting-started/msys2/>

现在的 Windows 新手如果想学 GCC，推荐 MSYS2 的 UCRT64 环境，而不是随便下载一个多年未更新的 MinGW 压缩包。

#### 方案 B：LLVM / Clang

- LLVM：<https://llvm.org/>
- LLVM Releases：<https://github.com/llvm/llvm-project/releases>

Clang 在 Linux、macOS、跨平台工程和编译器相关学习中很常见。

### 2.3 Dev-C++

Dev-C++ 界面简单，适合刚接触 C/C++、课程机房或老师明确要求使用 Dev-C++ 的场景。

- Embarcadero Dev-C++：<https://www.embarcadero.com/free-tools/dev-cpp/free-download>

注意：**Dev-C++ 是 IDE；里面通常配套 GCC 工具链。** 如果你以后做大型工程，建议逐渐过渡到 Visual Studio、VS Code、CLion 等更现代的环境。

### 2.4 其他常见 C/C++ IDE

- CLion：<https://www.jetbrains.com/clion/download/>
- Code::Blocks：<https://www.codeblocks.org/downloads/>

### 2.5 CMake：以后做项目很常见

CMake 不是编译器，而是跨平台构建系统生成工具。大型 C/C++ 项目经常通过它组织源文件、库和编译参数。

- CMake：<https://cmake.org/download/>

常见检查命令：

```bash
g++ --version
clang++ --version
cmake --version
```

---

## 3. Python

Python 一般使用 **CPython 解释器**。安装 Python 后，通常还会同时使用 `pip` 管理第三方包。

### 3.1 Python 解释器

- Python 官方下载：<https://www.python.org/downloads/>

Windows 安装时建议注意：

- 可以勾选 **Add Python to PATH**；
- 如果没勾，也可以使用 Python Launcher（`py`）或之后手动配置 PATH；
- 不要同时在多个地方安装一堆 Python，却不知道终端实际调用的是哪一个。

检查：

```bash
python --version
python -m pip --version
```

Windows 上若 `python` 不可用，可以试：

```bash
py --version
```

### 3.2 Python IDE / 编辑器

- PyCharm：<https://www.jetbrains.com/pycharm/download/>
- VS Code：<https://code.visualstudio.com/Download>
- VS Code Python 扩展：<https://marketplace.visualstudio.com/items?itemName=ms-python.python>

### 3.3 Anaconda / Miniconda

如果以后学习数据分析、机器学习、深度学习，会频繁管理不同 Python 环境。

- Anaconda：<https://www.anaconda.com/download>
- Miniconda：<https://www.anaconda.com/docs/getting-started/miniconda/install>

**简单理解：** Anaconda 预装很多科学计算包；Miniconda 更轻量，按需安装。对于想自己管理环境的同学，Miniconda 往往更干净。

### 3.4 建议掌握虚拟环境

不要把所有项目的包都塞进同一个全局 Python。

Python 自带 `venv`：

```bash
python -m venv .venv
```

Windows 激活：

```bat
.venv\Scripts\activate
```

conda 用户则常用：

```bash
conda create -n myenv python
conda activate myenv
```

### 3.5 新生常用 Python 包

基础学习和课程实验可以先按需要安装，不必一次装完：

| 包 | 主要用途 | 官网 / 文档 |
|---|---|---|
| `numpy` | 数组、数值计算 | <https://numpy.org/install/> |
| `pandas` | 表格和数据分析 | <https://pandas.pydata.org/> |
| `matplotlib` | 基础绘图 | <https://matplotlib.org/stable/install/index.html> |
| `scipy` | 科学计算 | <https://scipy.org/install/> |
| `jupyterlab` | Notebook / 交互式实验 | <https://jupyter.org/install> |
| `openpyxl` | 读写 `.xlsx` | <https://openpyxl.readthedocs.io/> |
| `requests` | HTTP 请求 | <https://requests.readthedocs.io/> |
| `pytest` | 自动化测试 | <https://docs.pytest.org/> |
| `scikit-learn` | 传统机器学习 | <https://scikit-learn.org/stable/install.html> |

一组常见基础包示例：

```bash
python -m pip install numpy pandas matplotlib scipy jupyterlab openpyxl requests pytest
```

### 3.6 深度学习不要盲装

PyTorch、TensorFlow 可能涉及显卡驱动、CUDA、不同平台轮子，建议直接使用官网安装指令生成器：

- PyTorch：<https://pytorch.org/get-started/locally/>
- TensorFlow：<https://www.tensorflow.org/install/pip>

不要看到别人一句 `pip install ...` 就照抄，尤其是带 CUDA 的环境。

---

## 4. Java

Java 开发通常需要 **JDK**，而不是只装一个“Java 运行环境”。JDK 中包含编译器 `javac`、运行时和开发工具。

### 4.1 JDK

- OpenJDK：<https://jdk.java.net/>
- Oracle JDK：<https://www.oracle.com/java/technologies/downloads/>

如果课程指定 JDK 8、JDK 17、JDK 21 等，请严格按照课程版本配置。

检查：

```bash
java -version
javac -version
```

### 4.2 Java IDE

- IntelliJ IDEA：<https://www.jetbrains.com/idea/download/>
- Eclipse：<https://www.eclipse.org/downloads/>
- VS Code Java：<https://code.visualstudio.com/docs/languages/java>

### 4.3 Maven / Gradle

Java 项目稍微大一点后，会出现依赖管理和构建问题。

- Maven：<https://maven.apache.org/download.cgi>
- Gradle：<https://gradle.org/install/>

新生阶段不一定马上用，但要知道它们不是“Java 编译器”，而是项目构建和依赖管理工具。

---

## 5. JavaScript / TypeScript

浏览器能直接运行 JavaScript；如果要在本机终端、服务器端或做现代前端工程，通常安装 **Node.js**。

### 5.1 Node.js

- Node.js：<https://nodejs.org/en/download>

Node.js 通常会一起安装 `npm`。

检查：

```bash
node --version
npm --version
```

### 5.2 TypeScript

TypeScript 需要编译成 JavaScript 后运行。

- TypeScript：<https://www.typescriptlang.org/download/>

常见安装：

```bash
npm install -g typescript
```

检查：

```bash
tsc --version
```

### 5.3 IDE / 编辑器

- VS Code：<https://code.visualstudio.com/Download>
- WebStorm：<https://www.jetbrains.com/webstorm/download/>

### 5.4 常见包管理器

- npm：随 Node.js 安装，<https://www.npmjs.com/>
- pnpm：<https://pnpm.io/installation>
- Yarn：<https://yarnpkg.com/>

对于新生，先把 npm 学明白即可，不需要一上来同时使用三个包管理器。

---

## 6. C# / .NET

C# 现在通常使用 **.NET SDK** 开发。

- .NET SDK：<https://dotnet.microsoft.com/download>
- Visual Studio 2026：<https://visualstudio.microsoft.com/downloads/>
- Visual Studio Code：<https://code.visualstudio.com/Download>
- JetBrains Rider：<https://www.jetbrains.com/rider/download/>

检查：

```bash
dotnet --info
```

新建一个控制台项目：

```bash
dotnet new console -n HelloCSharp
cd HelloCSharp
dotnet run
```

---

## 7. Go

Go 官方工具链本身就包含编译器、格式化、测试、包管理等大量工具，环境相对统一。

- Go：<https://go.dev/dl/>
- VS Code Go：<https://marketplace.visualstudio.com/items?itemName=golang.go>
- GoLand：<https://www.jetbrains.com/go/download/>

检查：

```bash
go version
```

常见命令：

```bash
go mod init example
go run .
go test ./...
go fmt ./...
```

---

## 8. Rust

Rust 官方推荐通过 **rustup** 安装和管理工具链。安装后会得到 `rustc`（编译器）和 `cargo`（构建 + 包管理工具）。

- Rust 安装：<https://www.rust-lang.org/tools/install>
- RustRover：<https://www.jetbrains.com/rust/download/>
- rust-analyzer：<https://rust-analyzer.github.io/>

检查：

```bash
rustc --version
cargo --version
```

新建项目：

```bash
cargo new hello_rust
cd hello_rust
cargo run
```

---

## 9. Kotlin

Kotlin 常运行在 JVM 上，因此很多场景还需要 JDK。

- Kotlin 命令行编译器：<https://kotlinlang.org/docs/command-line.html>
- IntelliJ IDEA：<https://www.jetbrains.com/idea/download/>
- Android Studio：<https://developer.android.com/studio>

做 Android 开发时，通常直接安装 Android Studio，不需要自己从零拼工具链。

---

## 10. Swift

Swift 是 Apple 生态的重要语言，也可在 Windows / Linux 使用官方工具链。

- Swift 安装：<https://www.swift.org/install/>
- Xcode：<https://developer.apple.com/xcode/>

macOS / iOS 开发通常使用 Xcode；在 Windows / Linux 写 Swift 命令行程序可参考 Swift 官网的安装说明。

---

## 11. Dart / Flutter

Dart 是 Flutter 的主要开发语言。学习 Flutter 时一般直接按 Flutter 官方文档安装，Flutter SDK 会带来所需的 Dart 环境。

- Dart：<https://dart.dev/get-dart>
- Flutter：<https://docs.flutter.dev/get-started/install>
- Android Studio：<https://developer.android.com/studio>
- VS Code：<https://code.visualstudio.com/Download>

做 Android 模拟器时还要注意虚拟化支持、SDK 和设备镜像占用的磁盘空间。

---

## 12. PHP

PHP 是常见的 Web 服务端脚本语言。

- PHP：<https://www.php.net/downloads.php>
- Composer（PHP 依赖管理）：<https://getcomposer.org/download/>
- PhpStorm：<https://www.jetbrains.com/phpstorm/download/>
- VS Code：<https://code.visualstudio.com/Download>
- XAMPP（Apache + MariaDB + PHP 等的集成环境）：<https://www.apachefriends.org/>

新手做 Web 实验时 XAMPP 上手快，但要知道它是“一套集成环境”，不是 PHP 语言本身。

---

## 13. Ruby

- Ruby 官方下载：<https://www.ruby-lang.org/zh_cn/downloads/>
- Windows RubyInstaller：<https://rubyinstaller.org/downloads/>
- Bundler：<https://bundler.io/>
- RubyMine：<https://www.jetbrains.com/ruby/download/>
- VS Code：<https://code.visualstudio.com/Download>

检查：

```bash
ruby --version
gem --version
```

---

## 14. R

R 主要用于统计分析、数据科学和科研计算。

- R / CRAN：<https://cran.r-project.org/>
- RStudio Desktop：<https://posit.co/download/rstudio-desktop/>

安装顺序通常是：**先安装 R，再安装 RStudio**。RStudio 是 IDE，不替代 R 本身。

常用包可按课程需要安装，例如：

```r
install.packages("tidyverse")
```

---

## 15. MATLAB

MATLAB 是数值计算、工程建模、信号处理、控制等课程常见的商业软件。

- MathWorks 下载：<https://www.mathworks.com/downloads/>
- MATLAB Online：<https://matlab.mathworks.com/>

MATLAB 通常需要学校或个人许可证。不要从不明来源下载“破解版”。

---

## 16. SQL：需要的是数据库系统，而不是“SQL 编译器”

SQL 是操作关系数据库的语言。学习 SQL 时通常安装数据库管理系统（DBMS）和数据库客户端。

### 16.1 常见数据库

- MySQL：<https://dev.mysql.com/downloads/mysql/>
- PostgreSQL：<https://www.postgresql.org/download/>
- SQLite：<https://www.sqlite.org/download.html>

### 16.2 数据库客户端

- DBeaver：<https://dbeaver.io/download/>
- DataGrip：<https://www.jetbrains.com/datagrip/download/>

很多课程只需要 SQLite 或老师提供的数据库环境，不要还没上课就把 MySQL、PostgreSQL、SQL Server 全装一遍。

---

## 17. Julia

Julia 在科学计算、数值计算领域较常见。

- Julia：<https://julialang.org/downloads/>
- VS Code Julia 扩展：<https://www.julia-vscode.org/>

Julia 自带包管理器，可在 REPL 中通过 `]` 进入包模式。

---

## 18. Shell：PowerShell、Bash 与 WSL

Shell 本身不是“编程课专属工具”，但计算机专业越往后越离不开命令行。

### 18.1 PowerShell

Windows 自带 Windows PowerShell，新版 PowerShell 可单独安装：

- PowerShell：<https://github.com/PowerShell/PowerShell>

### 18.2 Git Bash

安装 Git for Windows 后会得到 Git Bash：

- Git：<https://git-scm.com/download/win>

### 18.3 WSL

WSL 可以在 Windows 中使用 Linux 环境：

- WSL 文档：<https://learn.microsoft.com/windows/wsl/install>

如果当前课程只需要 Dev-C++ 或 Visual Studio，不必为了“看起来专业”强行使用 WSL；但以后学习 Linux、后端、编译工具链时很有用。

---

## 19. 一个新生够用的安装组合

### 19.1 只上程序设计基础 / C++

推荐任选一种：

- **省心路线**：Visual Studio 2026 Community；
- **轻量路线**：Dev-C++（如果课程明确使用）；
- **通用路线**：VS Code + MSYS2/GCC。

### 19.2 同时学 C++、Python、Java

可以考虑：

1. VS Code（通用编辑器）；
2. Visual Studio 2026 Community（C/C++）；
3. Python + PyCharm（或 VS Code）；
4. JDK + IntelliJ IDEA；
5. Git for Windows。

### 19.3 准备学 AI / 数据分析

建议在上面的基础上再增加：

1. Miniconda 或 Anaconda；
2. JupyterLab；
3. NumPy、pandas、Matplotlib、SciPy、scikit-learn；
4. 真正需要深度学习时，再根据显卡和课程要求安装 PyTorch / TensorFlow。

---

## 20. 最后检查：软件到底装成功没有

不要只看桌面有没有图标。最可靠的办法之一是打开终端检查：

```bash
g++ --version
python --version
java -version
javac -version
node --version
git --version
```

如果出现“不是内部或外部命令”“command not found”，常见原因有：

1. 根本没安装；
2. 安装了，但没有加入 PATH；
3. 终端没有重开；
4. 电脑里有多个版本，PATH 指向了另一个；
5. VS Code 选择的解释器/编译器和终端里的不是同一个。

遇到环境问题时，先查 **实际路径、版本、PATH**，往往比反复卸载重装更有效。
