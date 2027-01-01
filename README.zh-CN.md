[English](README.md) | 简体中文

# rust-protobuf

<!-- https://travis-ci.org/stepancheg/rust-protobuf.png -->
[![crates.io version][crates-io-shields]][crates-io]
[![docs.rs][docs-rs-shields]][docs-rs]
[![GitHub Workflow Status][actions-shields]][actions]
[![License][license-shields]][license]

[crates-io]: https://crates.io/crates/protobuf
[crates-io-shields]: https://img.shields.io/crates/v/protobuf.svg
[docs-rs]: https://docs.rs/protobuf
[docs-rs-shields]: https://img.shields.io/badge/docs.rs-rustdoc-green.svg
[actions]: https://github.com/stepancheg/rust-protobuf/actions?query=workflow%3ACI
[actions-shields]: https://img.shields.io/github/workflow/status/stepancheg/rust-protobuf/CI
[license]: https://github.com/stepancheg/rust-protobuf/blob/master/LICENSE.txt
[license-shields]: https://img.shields.io/crates/l/protobuf.svg

# 生命周期终结（End of life）

本实现已临近生命周期终点。官方的 protobuf 实现（并非基于本实现）正在路上，
将以 protobuf=4 的形式发布。请在 [protobuf 仓库](https://github.com/protocolbuffers/protobuf/tree/main/rust) 关注进展。

# 原版 README

[Protobuf](https://developers.google.com/protocol-buffers/docs/overview) 的 [Rust](https://www.rust-lang.org/) 实现。

* 纯 Rust 编写
* 生成 Rust 代码
* 为生成的代码提供运行时库支持
  （Coded{Input|Output}Stream impl）
* 同时支持 Protobuf 2 和 3 两个版本
* 以及更多

## 文档在哪里

文档[托管在 docs.rs 上](https://docs.rs/protobuf)。

## 版本与分支

### 版本 3

版本 3 是当前的稳定版本。相比版本 2，它实现了：
* 运行时反射
* JSON 与文本格式的解析和输出
* 动态消息（可以在运行时从 `.proto` 文件直接创建消息，无需代码生成）

### 版本 2

版本 2 是上一个稳定版本。2.x 版本只会应用最关键的 bug 修复，其他情况下不再维护。

### 寻求帮助

本 crate **急需帮助**：
* **一位新的维护者**，此外还需要
* 测试
* 文档
* 可用作文档的示例
* 关于 API 设计的反馈
* 关于实现的反馈
* pull request

## 更新日志

查看 [CHANGELOG.md](CHANGELOG.md) 获取变更列表以及各版本之间的兼容性问题。

## 相关项目

* [prost](https://github.com/tokio-rs/prost) —— 另一个 Rust 的 protobuf 实现，还包含 gRPC 实现
* [quick-protobuf](https://github.com/tafia/quick-protobuf) —— 另一种 Rust 的 protobuf 实现
* [grpc-rs](https://github.com/pingcap/grpc-rs/) —— 另一个 Rust 的 gRPC 实现
* [grpc-rust](https://github.com/stepancheg/grpc-rust) —— 基于本库的 gRPC 不完整实现
