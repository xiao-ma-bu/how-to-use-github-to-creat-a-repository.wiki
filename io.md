Go 的 IO 体系基于流式接口抽象设计，核心是 io.Reader 和 io.Writer 两大标准接口，文件、网络、内存、管道等所有数据源都实现这套接口，实现业务逻辑与具体数据源解耦。以下按模块说明用途、核心能力与项目实践思路。
一、核心抽象层：io 包
用途：定义 IO 操作的通用接口与工具函数，是所有 IO 能力的底层规范。
核心接口
io.Reader：只读抽象，方法 Read(p []byte) (n int, err error)，所有可读数据源均实现该接口；读到流末尾返回 io.EOF 错误（正常结束标志）。
io.Writer：只写抽象，方法 Write(p []byte) (n int, err error)，所有可写目标均实现该接口。
io.Closer：资源释放抽象，方法 Close() error，用于关闭文件、连接等系统资源。
组合接口：ReadWriter、ReadCloser、WriteCloser 等，组合读写 + 关闭能力。
核心工具函数
io.Copy(dst Writer, src Reader)：自动完成源到目标的数据流拷贝，无需手动管理缓冲区，常用于文件转存、网络转发。
io.ReadAll(r Reader)：一次性读取全部数据到字节切片，仅适用于小数据量场景。
io.WriteString(w Writer, s string)：直接向 Writer 写入字符串，省略字节转换。
io.LimitReader(r Reader, n int64)：限制最大读取字节数，防止大文件 / 恶意数据撑爆内存。
io.MultiWriter(writers ...Writer)：一份输入同时写入多个目标，典型场景：日志同时输出到文件 + 控制台。
io.MultiReader(readers ...Reader)：合并多个 Reader，按顺序连续读取。
二、文件系统 IO：os 包
用途：操作本地文件与目录，是最常用的持久化 IO 方式。
核心函数
os.Open(name)：只读模式打开文件，返回 *os.File（实现了 Reader/Writer/Closer）。
os.OpenFile(name, flag, perm)：自定义模式打开；flag 控制读写 / 追加 / 创建 / 截断（如 os.O_RDWR|os.O_CREATE|os.O_APPEND），perm 为文件权限（如 0644）。
os.Create(name)：创建 / 清空文件，以可写模式打开。
os.ReadFile(name)：一次性读取整个文件内容，适合小文件，无需手动关闭。
os.WriteFile(name, data []byte, perm os.FileMode)：一次性写入字节数据到文件，覆盖原有内容，适合小文件持久化。
os.MkdirAll(path, perm)：递归创建多级目录。
os.RemoveAll(path)：递归删除文件或目录。
文件对象核心方法
Read/Write：基础字节读写。
Seek(offset int64, whence int)：移动文件指针，实现随机读写。
Close：关闭文件释放资源，必须配合 defer 调用。
三、缓冲 IO：bufio 包
用途：为底层 IO 增加内存缓冲区，减少系统调用次数，显著提升频繁小数据读写的性能；同时提供按行、按分隔符读写的便捷 API。
核心类型
bufio.Reader（缓冲读）
ReadString(delim byte)：读取到指定分隔符为止，如 ReadString('\n') 读取一行。
ReadBytes(delim byte)：同上，返回字节切片。
bufio.Writer（缓冲写）
WriteString(s string)：写入字符串到缓冲区。
Flush()：手动将缓冲区数据刷入底层 Writer，必须调用，否则数据可能未真正落地。
bufio.Scanner（逐行扫描）
专门用于按行读取大文件，默认按换行符分割，支持自定义分割规则。
Scan() 推进到下一行，返回 false 表示读取结束；Text()/Bytes() 获取当前行内容。
四、内存 IO：bytes / strings 包
用途：在内存中模拟 IO 流，无磁盘 / 网络开销，用于数据拼接、接口适配、单元测试等场景。
bytes.Buffer
可变字节缓冲区，同时实现 io.Reader 和 io.Writer。
用途：高效拼接字符串 / 字节数据（替代循环 + 拼接）、作为临时内存缓存、给接口传递可读写的内存流。
核心方法：WriteString、Bytes()、String()、Read。
strings.Reader
只读字符串流，将字符串包装为 io.Reader。
用途：把字符串适配给需要 io.Reader 参数的函数 / 接口，无需转成字节切片。
五、项目中的选型与实践思路
小文件读写优先极简 API
配置文件、小文本等直接用 os.ReadFile / os.WriteFile，代码最简洁，无需手动管理打开关闭。
大文件必须流式处理
日志、大数据文件绝对禁止一次性读取（io.ReadAll、os.ReadFile），使用 bufio.Scanner 逐行处理，或分块读取，处理一块释放一块，避免内存溢出。
频繁小读写加缓冲
日志写入、网络小包通信等场景，在底层 IO 外包裹一层 bufio.Reader/Writer，大幅降低系统调用频率，提升吞吐量；写操作结束后必须调用 Flush。
流转发直接用标准工具
文件上传下载、代理转发、数据拷贝场景，直接使用 io.Copy，底层自动优化缓冲区，无需自己实现读写循环。
资源释放强制规范
所有实现 io.Closer 的资源（文件、网络连接、管道），必须在打开后立即用 defer 调用 Close，防止资源泄漏。
不可信输入做边界限制
读取网络上传、外部输入的数据流时，用 io.LimitReader 限制最大读取大小，防范恶意大文件导致的内存耗尽。
多目标输出用组合模式
需要同时输出到多个位置（如日志同时写文件 + 控制台），用 io.MultiWriter 聚合多个 Writer，业务逻辑只写一次即可。
字符串拼接用 Buffer
循环拼接字符串时，必须用 bytes.Buffer 或 strings.Builder，避免每次 + 操作都分配新内存。
