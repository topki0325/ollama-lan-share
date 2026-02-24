# Ollama LAN Share

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**English** | [中文](#chinese)

Ollama LAN Share is a GUI application for securely sharing Ollama AI models over LAN. Supports password protection, model whitelisting, and automatic discovery.

---

## ✨ Features

- 🌐 **LAN Auto-Discovery**: Automatically discover Ollama sharing instances in the network via UDP broadcast
- 🔒 **Optional Password Protection**: Add password authentication for shared Ollama API
- 📋 **Model Whitelist**: Restrict accessible model list
- 🖥️ **Native GUI**: Cross-platform desktop application based on eframe/egui
- 🔄 **Load Balancing**: Support round-robin load balancing for multiple sharing instances
- 🛡️ **Security Protection**: Prevent SSRF, DoS, and timing attacks

---

## 🚀 Quick Start

### System Requirements

- Rust 1.70+
- Ollama (local installation)

### Installation

```bash
git clone https://github.com/yourusername/ollama-lan-share.git
cd ollama-lan-share
cargo build --release
```

### Running

```bash
cargo run --bin ollama_lan_share_gui
```

---

## 📖 Usage Guide

1. Launch the application
2. In the "Groups" tab, create or join a group
3. In the "Chat" tab, configure sharing settings:
   - Enable sharing
   - Select models to share
   - Set password (optional)
4. Other devices will automatically discover your sharing instance

---

## 🔌 API Interface

### Ollama Sharing API

When sharing is enabled, the application starts a local proxy server (port 11435).

#### Basic Call

```bash
curl -X POST http://<host>:11435/api/chat \
  -H "Content-Type: application/json" \
  -H "x-vas-key: <password>" \
  -d '{
    "model": "llama2",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

#### Parameter Description

- `host`: IP address of the sharing host
- `password`: If password is set, provide it in the `x-vas-key` header
- `model`: Must be one of the allowed models
- Other parameters are the same as Ollama API

---

## 🏗️ Architecture

- **Network Discovery**: UDP broadcast protocol, port 45555
- **Proxy Server**: Axum HTTP server, port 11435
- **Security**: HMAC verification, IP whitelist, constant-time password comparison

---

## 🤝 Contributing

Contributions are welcome! Please submit Issues or Pull Requests.

---

## 📄 License

MIT License

---

## 📞 Contact

- Email: 259901434@qq.com
- GitHub: [https://github.com/yourusername/ollama-lan-share](https://github.com/yourusername/ollama-lan-share)

---

<a name="chinese"></a>
# Ollama LAN Share (中文)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[English](#ollama-lan-share) | **中文**

Ollama LAN Share 是一个用于在局域网内安全共享 Ollama AI 模型的 GUI 应用程序。支持密码保护、模型白名单和自动发现。

---

## ✨ 特性

- 🌐 **LAN 自动发现**: 通过 UDP 广播自动发现网络中的 Ollama 共享实例
- 🔒 **可选密码保护**: 为共享的 Ollama API 添加密码验证
- 📋 **模型白名单**: 限制可访问的模型列表
- 🖥️ **原生 GUI**: 基于 eframe/egui 的跨平台桌面应用
- 🔄 **负载均衡**: 支持多个共享实例的轮询负载均衡
- 🛡️ **安全防护**: 防止 SSRF、DoS 和时序攻击

---

## 🚀 快速开始

### 系统要求

- Rust 1.70+
- Ollama (本地安装)

### 安装

```bash
git clone https://github.com/yourusername/ollama-lan-share.git
cd ollama-lan-share
cargo build --release
```

### 运行

```bash
cargo run --bin ollama_lan_share_gui
```

---

## 📖 使用指南

1. 启动应用程序
2. 在"Groups"选项卡中创建或加入组
3. 在"Chat"选项卡中配置共享设置：
   - 启用共享
   - 选择要共享的模型
   - 设置密码（可选）
4. 其他设备将自动发现你的共享实例

---

## 🔌 API 调用接口

### Ollama 共享 API

当启用共享时，应用在本地启动代理服务器 (端口 11435)。

#### 基本调用

```bash
curl -X POST http://<host>:11435/api/chat \
  -H "Content-Type: application/json" \
  -H "x-vas-key: <password>" \
  -d '{
    "model": "llama2",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

#### 参数说明

- `host`: 共享主机的 IP 地址
- `password`: 如果设置了密码，则在 `x-vas-key` 头中提供
- `model`: 必须是允许的模型之一
- 其他参数与 Ollama API 相同

---

## 🏗️ 架构

- **网络发现**: UDP 广播协议，端口 45555
- **代理服务器**: Axum HTTP 服务器，端口 11435
- **安全**: HMAC 验证、IP 白名单、常量时间密码比较

---

## 🤝 贡献

欢迎贡献！请提交 Issue 或 Pull Request。

---

## 📄 许可证

MIT License

---

## 📞 联系

- 邮箱: 259901434@qq.com
- GitHub: [https://github.com/yourusername/ollama-lan-share](https://github.com/yourusername/ollama-lan-share)</content>
<parameter name="filePath">d:\文档\vga-swarm\crates\ollama-lan-share\README.md