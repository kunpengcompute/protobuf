# 版本说明书

## 版本配套说明

### 产品版本信息

| 产品名称 | Kunpeng BoostKit |
|----------|-----------------|
| 产品版本 | 26.1.RC1 |
| 软件名称 | Protobuf（Kunpeng Protobuf优化版） |
| 软件版本 | V1.0.1 |

### 与操作系统、编译器和CPU配套说明

|操作系统|CPU类型|编译器|
|--|--|--|
|openEuler 22.03 LTS SP3<br>openEuler 24.03 LTS SP3|鲲鹏950处理器|Clang 16.0.6 <br>GCC 12.3.1|

## 版本更新说明

### V1.0.1

**新增特性**

|特性描述|更新说明|
|--|--|
|Map和StringBlock解析优化|通过预判连续元素数量（lookahead）和预分配容量，减少解析过程中的内存重分配次数。针对Map字段，使用`InsertNodeWithoutResizeCheck`跳过冗余的扩容检查；针对Repeated String字段，引入`AppendString`替代`ReadString`，并启用StringBlock TLS缓存，降低内存分配开销。|
|C++23 resize_and_overwrite支持|在`AppendPartialToString`中使用C++23标准的`resize_and_overwrite`方法，避免不必要的零初始化，提升序列化性能。当编译器支持该特性时自动启用。|

**修改特性**

无

**删除特性**

无

### V1.0.0

**新增特性**

|特性描述|更新说明|
|--|--|
|新增varint编解码优化|针对`coded_stream.h`与`parse_context.h`的varint编解码路径进行循环展开与向量化优化，提升packed数组编解码性能。|

**修改特性**

无

**删除特性**

无

## 版本配套文档

### V1.0.1版本配套文档

| 文档名称 | 内容简介 | 交付形式 |
|----------|----------|----------|
| 《版本说明书》 | 提供基于鲲鹏优化的Protobuf每个发布版本的基础信息和特性更新说明。 | 开源仓 |
| 《安装指南》 | 提供基于鲲鹏优化的Protobuf的环境配置与编译安装的详细指导。 | 开源仓 |
| 《快速入门》 | 提供基于鲲鹏优化的Protobuf快速上手示例与编译运行说明。 | 开源仓 |
| 《API参考》 | 提供varint编解码优化相关接口说明与函数定义。 | 开源仓 |

### 获取文档的方法

您可以通过访问[开源仓](https://gitcode.com/boostkit/protobuf)浏览和获取相关文档。

## 修订记录
 
| 文档版本 | 发布日期 | 修改说明 |
| :--- | :--- | :--- |
| 01 | 2026-06-30 | 第一次正式发布。 |
