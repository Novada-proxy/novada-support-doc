# SDKs

Novada 提供官方开源 SDK，助你在几分钟内完成 API 集成——无需自己编写鉴权、重试或请求签名等样板代码。每个 SDK 都遵循对应语言的惯用写法，在支持的语言中提供完整类型定义，并由 Novada 团队维护。

### 可用 SDK

| 语言      | 包名                  | 仓库                                                                      |
| ------- | ------------------- | ----------------------------------------------------------------------- |
| Python  | `novada`            | [NovadaLabs/novada-python](https://github.com/NovadaLabs/novada-python) |
| Node.js | `novada`            | [NovadaLabs/novada-nodejs](https://github.com/NovadaLabs/novada-nodejs) |
| Go      | `novada-go`         | [NovadaLabs/novada-go](https://github.com/NovadaLabs/novada-go)         |
| Java    | `novada-java`       | [NovadaLabs/novada-java](https://github.com/NovadaLabs/novada-java)     |
| PHP     | `novadalabs/novada` | [NovadaLabs/novada-php](https://github.com/NovadaLabs/novada-php)       |
| C++     | `novada-cpp`        | [NovadaLabs/novada-cpp](https://github.com/NovadaLabs/novada-cpp)       |

> **没有你使用的语言？** 你可以直接通过 HTTP 调用 Novada API。详见 API 参考。

***

### 安装

选择你的语言，使用偏好的包管理器安装 SDK。

<details open>

<summary>Python</summary>

**环境要求：** Python 3.8+

```bash
pip install novada
```

</details>

<details>

<summary>Node.js</summary>

**环境要求：** Node.js 16+

```bash
npm install novada
# 或
yarn add novada
# 或
pnpm add novada
```

</details>

<details>

<summary>Go</summary>

**环境要求：** Go 1.20+

```bash
go get github.com/NovadaLabs/novada-go
```

</details>

<details>

<summary>Java</summary>

**Maven**

```xml
<dependency>
    <groupId>com.novada</groupId>
    <artifactId>novada-java</artifactId>
    <version>1.0.0</version>
</dependency>
```

**Gradle**

```gradle
implementation "com.novada:novada-java:1.0.0"
```

</details>

<details>

<summary>PHP</summary>

**环境要求：** PHP 8.0+

```bash
composer require novadalabs/novada
```

</details>

<details>

<summary>C++</summary>

通过 CMake 安装。构建说明请参见[仓库 README](https://github.com/NovadaLabs/novada-cpp)。

</details>

***

### 快速开始

每个 Novada SDK 都遵循相同的三步流程：使用 API 密钥**初始化客户端**、**发送请求**、**处理响应**。

以下示例通过 Web Unlocker 抓取一个页面。

<details open>

<summary>Python</summary>

```python
from novada import Novada

client = Novada(api_key="YOUR_API_KEY")

response = client.web_unlocker.get(
    url="https://example.com",
)

print(response.status_code)
print(response.body)
```

</details>

<details>

<summary>Node.js</summary>

```javascript
import { Novada } from "novada";

const client = new Novada({ apiKey: "YOUR_API_KEY" });

const response = await client.webUnlocker.get({
  url: "https://example.com",
});

console.log(response.statusCode);
console.log(response.body);
```

</details>

<details>

<summary>Go</summary>

```go
package main

import (
    "context"
    "fmt"

    "github.com/NovadaLabs/novada-go"
)

func main() {
    client := novada.NewClient("YOUR_API_KEY")

    resp, err := client.WebUnlocker.Get(context.Background(), &novada.WebUnlockerParams{
        URL: "https://example.com",
    })
    if err != nil {
        panic(err)
    }

    fmt.Println(resp.StatusCode)
    fmt.Println(resp.Body)
}
```

</details>

> 请将 `YOUR_API_KEY` 替换为你在 Novada 控制台获取的密钥。

***

### 鉴权

所有 SDK 均使用你的 Novada API 密钥进行鉴权。初始化客户端时传入密钥，SDK 会为每个请求自动附加正确的 `Authorization` 请求头：

```http
Authorization: Bearer YOUR_API_KEY
```

我们建议从环境变量读取密钥，而不是硬编码在代码中：

```bash
export NOVADA_API_KEY="your_api_key"
```

```python
import os
from novada import Novada

client = Novada(api_key=os.environ["NOVADA_API_KEY"])
```

> **请妥善保管你的密钥。** 切勿将 API 密钥提交到版本控制，或暴露在客户端（浏览器或移动端）代码中。一旦密钥泄露，请立即在控制台中轮换。

***

### 功能特性

每个 SDK 都覆盖 Novada 的完整产品能力，并内置面向生产环境的默认配置：

| 能力                           | 说明                               |
| ---------------------------- | -------------------------------- |
| **住宅代理（Residential Proxy）**  | 通过 Novada 的住宅 IP 池转发请求。          |
| **浏览器 API（Browser API）**     | 驱动真实的云端浏览器会话。                    |
| **无头浏览器（Browserless）**       | 无需自建基础设施即可渲染并抓取 JavaScript 重度页面。 |
| **Web Unlocker**             | 自动绕过反爬虫防护。                       |
| **会话管理（Session Management）** | 跨请求保持会话并复用粘性 IP。                 |
| **自动重试**                     | 内置指数退避重试，应对瞬时故障。                 |
| **类型化错误**                    | 提供结构化异常，便于清晰、可捕获的错误处理。           |

每个仓库的 `examples/` 目录下都提供了各项能力的完整可运行示例。

***

### 版本管理

Novada SDK 遵循[语义化版本（Semantic Versioning）](https://semver.org/)。破坏性变更仅在主版本中发布，并记录在各仓库的 `CHANGELOG.md` 中。生产环境中建议锁定主版本号。

***

### 支持与贡献

需要帮助或发现了 Bug？

* **提交 Issue** —— 在对应的 GitHub 仓库中提交 issue。
* **参与贡献** —— 欢迎提交 Bug 报告、功能建议和 Pull Request，详见各仓库的 `CONTRIBUTING.md`。
* **联系我们** —— 如需账户或集成方面的帮助，请联系 Novada 支持团队。
* **API 详情** —— 接口级文档请查阅 API 参考。
