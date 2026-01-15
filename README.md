# 子网计算服务 subnet-calculator

一个基于Model Context Protocol的服务，提供IPv4子网规划工具，包括子网大小计算、通配符掩码生成、网关选择和主机验证等功能。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| calculate_subnet | Calculate subnet details given a base IP and required hosts. |
| calculate_wildcard_mask | Generate OSPF wildcard mask details for a subnet. |
| validate_ip_in_subnet | Validate that an IP address belongs to a subnet and provide context. |
| calculate_subnet_from_mask | Calculate network information from an IP address and subnet mask. |
| get_nth_usable_ip | Return the Nth usable IP address in a subnet. |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419063177219](https://mcp.xiaobenyang.com/inspector/1777419063177219)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419063177219](https://mcp.xiaobenyang.com/inspector/1777419063177219)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "子网计算服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419063177219/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "子网计算服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419063177219/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "子网计算服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419063177219",
          },
          "transport": "stdio"
        }
      }
}

```
