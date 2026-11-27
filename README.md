# CyberChef

[![主分支构建、测试与部署](https://github.com/gchq/CyberChef/workflows/Master%20Build,%20Test%20&%20Deploy/badge.svg)](https://github.com/gchq/CyberChef/actions?query=workflow%3A%22Master+Build%2C+Test+%26+Deploy%22)
[![npm](https://img.shields.io/npm/v/cyberchef.svg)](https://www.npmjs.com/package/cyberchef)
[![Apache 2.0 许可证](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/gchq/CyberChef/blob/master/LICENSE)
[![Gitter](https://badges.gitter.im/gchq/CyberChef.svg)](https://gitter.im/gchq/CyberChef?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge)

#### *网络数据处理的瑞士军刀*

CyberChef 是一款简单直观的网页应用，可以在浏览器里执行各种数据处理操作。从 XOR、Base64 等简单操作，到 AES、DES、Blowfish 等较复杂的加密操作，它都能处理。它还可以生成二进制和十六进制转储、压缩和解压数据、计算哈希值和校验和、解析 IPv6 地址和 X.509 数据、转换字符编码等。

CyberChef 的设计目标是让有无技术背景的分析人员都能完成复杂的数据处理，而不必亲自操作复杂工具或实现算法。它由一名分析人员利用分配给创新项目的 10% 工作时间构思、设计和开发，并在数年间逐步完善。

## 目录

- [官方网站](#官方网站)
- [本地运行](#本地运行)
  - [使用 Docker](#使用-docker)
  - [从源码构建](#从源码构建)
- [使用方式](#使用方式)
- [功能](#功能)
- [分享链接](#分享链接)
- [浏览器支持](#浏览器支持)
- [Node.js 支持](#nodejs-支持)
- [安全](#安全)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 官方网站

欢迎访问 [CyberChef 官方网站][1]，动手试试吧！

## 本地运行

你可以用 Docker 运行 CyberChef（无需安装构建工具链），也可以用 Node.js 从源码构建。

### 使用 Docker

**前提条件**

- 安装 [Docker](https://www.docker.com/products/docker-desktop/)，并确保 Docker Desktop 已启动。

#### 方式一：自行构建 Docker 镜像

1. 构建 Docker 镜像：

   ```bash
   docker build --tag cyberchef --ulimit nofile=10000 .
   ```

2. 运行 Docker 容器：

   ```bash
   docker run -it -p 8080:8080 cyberchef
   ```

3. 用浏览器打开 `http://localhost:8080`。

#### 方式二：使用预构建镜像

如果想跳过构建步骤，可以直接使用预构建镜像：

```bash
docker run -it -p 8080:8080 ghcr.io/gchq/cyberchef:latest
```

然后用浏览器打开 `http://localhost:8080`。

该镜像由项目的 [GitHub Actions 工作流](.github/workflows/releases.yml)构建并发布。

### 从源码构建

如果想开发 CyberChef，或不使用 Docker 就运行它，可以直接用 Node.js 构建。

**前提条件**

- [Node.js](https://nodejs.org/) `v24`（参见 [Node.js 支持](#nodejs-支持)）。

> [!NOTE]
> 可以用 [nvm](https://github.com/nvm-sh/nvm) 管理 Node.js 版本，并切换到[项目指定的开发版本](./.nvmrc)，避免与本机其他项目的 Node.js 版本冲突。

**安装**

```bash
git clone https://github.com/gchq/CyberChef.git
cd CyberChef
npm install
```

**常用命令**

| 命令 | 说明 |
| --- | --- |
| `npm start` | 启动支持实时重载的开发服务器，访问地址为 `http://localhost:8080`。 |
| `npm run build` | 构建生产版本，输出到 `build/prod` 目录。 |
| `npm test` | 运行 Node.js 测试和操作测试。 |
| `npm run testui` | 运行浏览器 UI 测试。 |
| `npm run lint` | 按代码检查规则检查项目。 |
| `npm run newop` | 运行交互式快速入门脚本，生成新操作的代码骨架。 |

如果在构建大型配方时遇到内存不足，可以用 `npm run setheapsize` 增大 Node.js 的堆内存上限。

## 使用方式

CyberChef 有四个主要区域：

1. 右上角的**输入**框：可以粘贴、键入或拖入要处理的文本或文件。
2. 右下角的**输出**框：显示处理结果。
3. 最左侧的**操作**列表：可以按分类浏览 CyberChef 提供的所有操作，也可以搜索。
4. 中间的**配方**区域：把要用的操作拖进来，再设置参数和选项。

你可以把任意数量的操作组合成简单或复杂的配方。例如：

- [解码 Base64 编码的字符串][2]
- [将日期和时间转换到另一个时区][3]
- [解析 Teredo IPv6 地址][4]
- [从十六进制转储还原数据，再解压][5]
- [解密并反汇编 Shellcode][6]
- [将多个时间戳显示为完整日期][7]
- [对不同类型的数据执行不同操作][8]
- [将部分输入内容用作操作参数][9]
- [从密文流开头提取初始化向量（IV），再执行 AES 解密][10]
- [用更简单的方式完成同样的 AES 解密][13]
- [自动识别多层嵌套编码][12]

## 功能

- **拖放**
  - 可以把操作拖入或拖出配方列表，也可以拖动来调整顺序。
  - 支持将最大约 2 GB 的文件拖入输入框，直接加载到浏览器。
- **自动执行（Auto Bake）**
  - 修改输入或配方时，CyberChef 会自动运行配方并立即更新输出。
  - 如果自动执行影响性能，例如输入非常大，可以关闭它并手动运行。
- **自动检测编码**
  - CyberChef 会用[多种方法](https://github.com/gchq/CyberChef/wiki/Automatic-detection-of-encoded-data-using-CyberChef-Magic)尝试识别数据的编码。如果找到适合处理该数据的操作，就会在输出区域显示 Magic 图标，点击即可解码。
- **断点**
  - 可以给配方中的任一操作设置断点，让配方在运行该操作前暂停。
  - 也可以逐个操作执行，查看每个阶段的数据。
- **保存和加载配方**
  - 有想重复使用的配方时，点击「保存配方」将它存入浏览器的本地存储，下次访问 CyberChef 时即可加载。
  - 也可以复制包含配方和输入内容的网址，方便与他人分享。
- **搜索**
  - 在搜索框输入操作名称或相关关键词，匹配的操作会立即显示。
- **高亮**
  - 选中输入或输出里的文本时，界面会显示偏移量和长度。能建立对应关系时，另一侧的相应数据也会高亮。例如，[选中输入中的「question」，查看它在输出中的位置][11]。
- **保存和加载文件**
  - 可以随时将输出保存为文件，也可以将文件拖入输入框来加载。视浏览器而定，支持最大约 2 GB 的文件；某些操作在处理这么大的数据时可能耗时很长。
- **完全在客户端运行**
  - 配方配置和输入内容（无论文本还是文件）都不会发送到 CyberChef 的 Web 服务器。处理在你自己的电脑上、由浏览器完成。
  - 因此，你可以把 CyberChef 下载到本地运行。用应用左上角的链接下载完整副本后，可以把它放到虚拟机里，分享给他人，或部署在隔离网络中。

## 分享链接

修改 CyberChef 网址中 `#` 后面的片段，即可指定页面打开时的初始设置。

格式为：`https://gchq.github.io/CyberChef/#recipe=Operation()&input=...`

支持的参数有 `recipe`、`input`（使用 Base64 编码）和 `theme`。

## 浏览器支持

CyberChef 支持以下浏览器：

- Google Chrome 50 或更新版本
- Mozilla Firefox 38 或更新版本

## Node.js 支持

CyberChef 完整支持 Node.js `v24`，并在 Node.js `v26` 成为当前 LTS 版本之前对其进行了测试。详见 [Node API Wiki 页面](https://github.com/gchq/CyberChef/wiki/Node-API)。

## 安全

请参阅 [CyberChef 安全政策](./SECURITY.md)。

## 参与贡献

给 CyberChef 添加新操作很简单！快速入门脚本会引导你完成整个过程。掌握基础 JavaScript，就可以编写 CyberChef 操作。

[贡献指南 Wiki 页面](https://github.com/gchq/CyberChef/wiki/Contributing)提供了安装步骤、添加操作和主题的方法，以及仓库结构、可用数据类型和代码规范。

- 把改动推送到你自己的 Fork。
- 提交 Pull Request。如果是第一次贡献，PR 上的 CLA 助手会提示你签署 [GCHQ 贡献者许可协议](https://cla-assistant.io/gchq/CyberChef)。它也会询问你是否愿意让 GCHQ 联系你，以表达对贡献的感谢，或向你介绍 GCHQ 的职位机会。

## 许可证

CyberChef 依据 [Apache 2.0 Licence](https://www.apache.org/licenses/LICENSE-2.0)发布，并受[Crown Copyright](https://www.nationalarchives.gov.uk/information-management/re-using-public-sector-information/uk-government-licensing-framework/crown-copyright/)保护。

[1]: https://gchq.github.io/CyberChef
[2]: https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true)&input=VTI4Z2JHOXVaeUJoYm1RZ2RHaGhibXR6SUdadmNpQmhiR3dnZEdobElHWnBjMmd1
[3]: https://gchq.github.io/CyberChef/#recipe=Translate_DateTime_Format('Standard%20date%20and%20time','DD/MM/YYYY%20HH:mm:ss','UTC','dddd%20Do%20MMMM%20YYYY%20HH:mm:ss%20Z%20z','Australia/Queensland')&input=MTUvMDYvMjAxNSAyMDo0NTowMA
[4]: https://gchq.github.io/CyberChef/#recipe=Parse_IPv6_address()&input=MjAwMTowMDAwOjQxMzY6ZTM3ODo4MDAwOjYzYmY6M2ZmZjpmZGQy
[5]: https://gchq.github.io/CyberChef/#recipe=From_Hexdump()Gunzip()&input=MDAwMDAwMDAgIDFmIDhiIDA4IDAwIDEyIGJjIGYzIDU3IDAwIGZmIDBkIGM3IGMxIDA5IDAwIDIwICB8Li4uLi6881cu/y7HwS4uIHwKMDAwMDAwMTAgIDA4IDA1IGQwIDU1IGZlIDA0IDJkIGQzIDA0IDFmIGNhIDhjIDQ0IDIxIDViIGZmICB8Li7QVf4uLdMuLsouRCFb/3wKMDAwMDAwMjAgIDYwIGM3IGQ3IDAzIDE2IGJlIDQwIDFmIDc4IDRhIDNmIDA5IDg5IDBiIDlhIDdkICB8YMfXLi6%2BQC54Sj8uLi4ufXwKMDAwMDAwMzAgIDRlIGM4IDRlIDZkIDA1IDFlIDAxIDhiIDRjIDI0IDAwIDAwIDAwICAgICAgICAgICB8TshObS4uLi5MJC4uLnw
[6]: https://gchq.github.io/CyberChef/#recipe=RC4(%7B'option':'UTF8','string':'secret'%7D,'Hex','Hex')Disassemble_x86('64','Full%20x86%20architecture',16,0,true,true)&input=MjFkZGQyNTQwMTYwZWU2NWZlMDc3NzEwM2YyYTM5ZmJlNWJjYjZhYTBhYWJkNDE0ZjkwYzZjYWY1MzEyNzU0YWY3NzRiNzZiM2JiY2QxOTNjYjNkZGZkYmM1YTI2NTMzYTY4NmI1OWI4ZmVkNGQzODBkNDc0NDIwMWFlYzIwNDA1MDcxMzhlMmZlMmIzOTUwNDQ2ZGIzMWQyYmM2MjliZTRkM2YyZWIwMDQzYzI5M2Q3YTVkMjk2MmMwMGZlNmRhMzAwNzJkOGM1YTZiNGZlN2Q4NTlhMDQwZWVhZjI5OTczMzYzMDJmNWEwZWMxOQ
[7]: https://gchq.github.io/CyberChef/#recipe=Fork('%5C%5Cn','%5C%5Cn',false)From_UNIX_Timestamp('Seconds%20(s)')&input=OTc4MzQ2ODAwCjEwMTI2NTEyMDAKMTA0NjY5NjQwMAoxMDgxMDg3MjAwCjExMTUzMDUyMDAKMTE0OTYwOTYwMA
[8]: https://gchq.github.io/CyberChef/#recipe=Fork('%5C%5Cn','%5C%5Cn',false)Conditional_Jump('1',false,'base64',10)To_Hex('Space')Return()Label('base64')To_Base64('A-Za-z0-9%2B/%3D')&input=U29tZSBkYXRhIHdpdGggYSAxIGluIGl0ClNvbWUgZGF0YSB3aXRoIGEgMiBpbiBpdA
[9]: https://gchq.github.io/CyberChef/#recipe=Register('key%3D(%5B%5C%5Cda-f%5D*)',true,false)Find_/_Replace(%7B'option':'Regex','string':'.*data%3D(.*)'%7D,'$1',true,false,true)RC4(%7B'option':'Hex','string':'$R0'%7D,'Hex','Latin1')&input=aHR0cDovL21hbHdhcmV6LmJpei9iZWFjb24ucGhwP2tleT0wZTkzMmE1YyZkYXRhPThkYjdkNWViZTM4NjYzYTU0ZWNiYjMzNGUzZGIxMQ
[10]: https://gchq.github.io/CyberChef/#recipe=Register('(.%7B32%7D)',true,false,false)Drop_bytes(0,32,false)AES_Decrypt(%7B'option':'Hex','string':'1748e7179bd56570d51fa4ba287cc3e5'%7D,%7B'option':'Hex','string':'$R0'%7D,16,'CTR','Hex','Raw',%7B'option':'Hex','string':''%7D,%7B'option':'Hex','string':''%7D,'Off')&input=NTFlMjAxZDQ2MzY5OGVmNWY3MTdmNzFmNWI0NzEyYWYyMGJlNjc0YjNiZmY1M2QzODU0NjM5NmVlNjFkYWFjNDkwOGUzMTljYTNmY2Y3MDg5YmZiNmIzOGVhOTllNzgxZDI2ZTU3N2JhOWRkNmYzMTFhMzk0MjBiODk3OGU5MzAxNGIwNDJkNDQ3MjZjYWVkZjU0MzZlYWY2NTI0MjljMGRmOTRiNTIxNjc2YzdjMmNlODEyMDk3YzI3NzI3M2M3YzcyY2Q4OWFlYzhkOWZiNGEyNzU4NmNjZjZhYTBhZWUyMjRjMzRiYTNiZmRmN2FlYjFkZGQ0Nzc2MjJiOTFlNzJjOWU3MDlhYjYwZjhkYWY3MzFlYzBjYzg1Y2UwZjc0NmZmMTU1NGE1YTNlYzI5MWNhNDBmOWU2MjlhODcyNTkyZDk4OGZkZDgzNDUzNGFiYTc5YzFhZDE2NzY3NjlhN2MwMTBiZjA0NzM5ZWNkYjY1ZDk1MzAyMzcxZDYyOWQ5ZTM3ZTdiNGEzNjFkYTQ2OGYxZWQ1MzU4OTIyZDJlYTc1MmRkMTFjMzY2ZjMwMTdiMTRhYTAxMWQyYWYwM2M0NGY5NTU3OTA5OGExNWUzY2Y5YjQ0ODZmOGZmZTljMjM5ZjM0ZGU3MTUxZjZjYTY1MDBmZTRiODUwYzNmMWMwMmU4MDFjYWYzYTI0NDY0NjE0ZTQyODAxNjE1YjhmZmFhMDdhYzgyNTE0OTNmZmRhN2RlNWRkZjMzNjg4ODBjMmI5NWIwMzBmNDFmOGYxNTA2NmFkZDA3MWE2NmNmNjBlNWY0NmYzYTIzMGQzOTdiNjUyOTYzYTIxYTUzZg
[11]: https://gchq.github.io/CyberChef/#recipe=XOR(%7B'option':'Hex','string':'3a'%7D,'Standard',false)To_Hexdump(16,false,false)&input=VGhlIGFuc3dlciB0byB0aGUgdWx0aW1hdGUgcXVlc3Rpb24gb2YgbGlmZSwgdGhlIFVuaXZlcnNlLCBhbmQgZXZlcnl0aGluZyBpcyA0Mi4
[12]: https://gchq.github.io/CyberChef/#recipe=Magic(3,false,false)&input=V1VhZ3dzaWFlNm1QOGdOdENDTFVGcENwQ0IyNlJtQkRvREQ4UGFjZEFtekF6QlZqa0syUXN0RlhhS2hwQzZpVVM3UkhxWHJKdEZpc29SU2dvSjR3aGptMWFybTg2NHFhTnE0UmNmVW1MSHJjc0FhWmM1VFhDWWlmTmRnUzgzZ0RlZWpHWDQ2Z2FpTXl1QlY2RXNrSHQxc2NnSjg4eDJ0TlNvdFFEd2JHWTFtbUNvYjJBUkdGdkNLWU5xaU45aXBNcTFaVTFtZ2tkYk51R2NiNzZhUnRZV2hDR1VjOGc5M1VKdWRoYjhodHNoZVpud1RwZ3FoeDgzU1ZKU1pYTVhVakpUMnptcEM3dVhXdHVtcW9rYmRTaTg4WXRrV0RBYzFUb291aDJvSDRENGRkbU5LSldVRHBNd21uZ1VtSzE0eHdtb21jY1BRRTloTTE3MkFQblNxd3hkS1ExNzJSa2NBc3lzbm1qNWdHdFJtVk5OaDJzMzU5d3I2bVMyUVJQ
[13]: https://gchq.github.io/CyberChef/#recipe=AES_Decrypt(%7B'option':'Hex','string':'1748e7179bd56570d51fa4ba287cc3e5'%7D,%7B'option':'Hex','string':'$R0'%7D,16,'CTR','Hex','Raw',%7B'option':'Hex','string':''%7D,%7B'option':'Hex','string':''%7D,'From%20start')&input=NTFlMjAxZDQ2MzY5OGVmNWY3MTdmNzFmNWI0NzEyYWYyMGJlNjc0YjNiZmY1M2QzODU0NjM5NmVlNjFkYWFjNDkwOGUzMTljYTNmY2Y3MDg5YmZiNmIzOGVhOTllNzgxZDI2ZTU3N2JhOWRkNmYzMTFhMzk0MjBiODk3OGU5MzAxNGIwNDJkNDQ3MjZjYWVkZjU0MzZlYWY2NTI0MjljMGRmOTRiNTIxNjc2YzdjMmNlODEyMDk3YzI3NzI3M2M3YzcyY2Q4OWFlYzhkOWZiNGEyNzU4NmNjZjZhYTBhZWUyMjRjMzRiYTNiZmRmN2FlYjFkZGQ0Nzc2MjJiOTFlNzJjOWU3MDlhYjYwZjhkYWY3MzFlYzBjYzg1Y2UwZjc0NmZmMTU1NGE1YTNlYzI5MWNhNDBmOWU2MjlhODcyNTkyZDk4OGZkZDgzNDUzNGFiYTc5YzFhZDE2NzY3NjlhN2MwMTBiZjA0NzM5ZWNkYjY1ZDk1MzAyMzcxZDYyOWQ5ZTM3ZTdiNGEzNjFkYTQ2OGYxZWQ1MzU4OTIyZDJlYTc1MmRkMTFjMzY2ZjMwMTdiMTRhYTAxMWQyYWYwM2M0NGY5NTU3OTA5OGExNWUzY2Y5YjQ0ODZmOGZmZTljMjM5ZjM0ZGU3MTUxZjZjYTY1MDBmZTRiODUwYzNmMWMwMmU4MDFjYWYzYTI0NDY0NjE0ZTQyODAxNjE1YjhmZmFhMDdhYzgyNTE0OTNmZmRhN2RlNWRkZjMzNjg4ODBjMmI5NWIwMzBmNDFmOGYxNTA2NmFkZDA3MWE2NmNmNjBlNWY0NmYzYTIzMGQzOTdiNjUyOTYzYTIxYTUzZg
