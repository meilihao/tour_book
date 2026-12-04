# llvm
llvm-project 仓库顶层目录我列一下，每个目录对应一个子项目：
- 编译器相关

	- `llvm` ：LLVM 核心, 由c++编写，包含中间表示（IR）、优化器、代码生成器、后端（比如 ARM 后端就在 llvm/lib/Target/ARM ），以及 llc、opt、llvm-objdump 这些基础工具

		-  llc 将 LLVM 中间表示 (IR) 编写的文件作为输入，并将其编译为位码、汇编器输出或二进制对象文件
	- `clang` ：`C/C++`编译器前端，负责把源码解析成 AST，再生成 LLVM IR。嵌入式相关的驱动逻辑在 clang/lib/Driver ，比如裸机平台工具链参数处理
	- `lld` ：链接器, linux主要用的是 ELF 格式的链接支持，对应 lld/ELF 目录
	- `compiler-rt` ：编译器运行时库，提供`__aeabi_* 、 __udivsi3`这类编译器隐含调用的辅助函数，以及 libclc_rt.builtins 相关的裸机支持
	- `libcxx 和 libcxxabi` ：C++ 标准库和 ABI 层。如果你的目标平台使用 C++，这两个模块是必要的
	- `libunwind` ：C++ 异常和栈展开支持
	- `test/ 和 utils/`` ：各模块对应的测试集和测试工具，其中 llvm-lit 是贯穿所有模块的测试驱动
	- polly: 向 LLVM 添加了另一组优化. 它基于一种叫做多面体模型的数学表示，使用这种方法，可以进行复杂的优化，如使用缓存局部优化的循环. MLIR 项目旨在为LLVM 提供多级中间表示

		MLIR 旨在为 LLVM 提供多级的间表示。LLVM IR 已经属于底层，并包括源语言的某些信息 (这些信息在编译器生成 IR 时丢失了). MLIR 使 LLVM IR 具有可扩展性，并在特定领域可以捕获该信息，可以在 mlir 目录中找到相应的源码.
	- clang-tools-extra: C/C++ 的其他工具

- 运行时库

	- compiler-rt : 提供了独立于编程语言的支持库. 它包括泛型函数，例如：可在 32 位 (i386) 机上使用的 64 位除法、各种 sanitizer、模糊库和分析库
	- libunwind 库提供了基于 DWARF 标准的堆栈展开帮助函数. 这通常用于 C++ 等语言的异常处理. 该库用 C 编写，函数没有绑定到特定的异常处理模型上
	- libcxxabi 库在 libunwind 上实现了 C++ 的异常处理，并为其提供了标准的 C++ 函数
	- libcxx 是 C++ 标准库的实现，包括 iostreams 和 STL. 另外，pstl 项目提供了并行版本的STL 算法
	- libclc 是 OpenCL 的运行时库。OpenCL 是异构并行计算的标准，有助于将计算任务转移到GPU 上
	- libc 旨在提供一个完整的 C 库。这个项目仍处于早期阶段
	- OpenMP 项目提供对 OpenMP API 的支持. OpenMP 可以帮助多线程编程

LLVM的代码有3种表示形式:
1. 内存编译器中的IR

	LLVM IR是基于静态单赋值（Static Single Assignment——SSA）的，并且提供了类型安全性、底层操作性、灵活性
1. 存于磁盘的bitcode
1. 用户可读的汇编码

## 构建
ref:
- [LLVM 定义的 CMake 变量](https://releases.llvm.org/23.1.0/docs/CMake.html#options-and-variables)

## FAQ
### 交叉编译要点
1. 字节顺序: 多字节值存储在内存中的顺序可以不同
1. 指针大小: 指针的大小随 CPU 架构的不同而不同
1. 类型差异: 数据类型通常与硬件密切相关

交叉编译时，需要使用以下工具:
1. 为目标生成代码的编译器
1. 可生成二进制文件的链接器
1. 目标的头文件和库