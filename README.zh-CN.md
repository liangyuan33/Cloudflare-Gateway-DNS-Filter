**[English](README.md)** | **[简体中文](README.zh-CN.md)** | **[Tiếng Việt](docs/vi.md)**

![Cloudflare Gateway](https://github.com/luxysiv/Cloudflare-Gateway-Pihole/assets/46205571/b8b7b12b-2fd8-4978-8e3c-2472a4167acb)

# Cloudflare Gateway DNS 过滤器 — 拦截 + 放行

> 使用 Cloudflare Gateway Zero Trust 实现类似 Pi-hole 的 DNS 广告拦截，并通过独立的放行规则使允许列表优先于拦截规则。

`献给开发者、运维人员，以及所有讨厌广告的人。`

---

# 定时运行

[![部署到 Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/luxysiv/cloudflare-gateway-pihole-trigger)

| 变量 | 说明 | 示例 |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | 具有 Workflow 权限且不会过期的 GitHub Personal Access Token | `ghp_xxxxxxxxxxxx` |
| `GITHUB_USER` | 你的 GitHub 用户名 | `luxysiv` |
| `GITHUB_REPO` | 你的仓库名称 | `Cloudflare-Gateway-DNS-Filter` |
| `WORKFLOW_ID` | 工作流文件名 | `main.yml` |

* 部署时建议使用私有仓库。

* 部署完成后，可以删除克隆的仓库。

---

## 工作原理

脚本在一次工作流运行中管理 Cloudflare Gateway DNS 的拦截和放行规则：

| 规则 | 操作 | 优先级 | 来源 |
| :--- | :--- | :--- | :--- |
| `[AdBlock-DNS-Filters] Block Ads` | 拦截 | 1000 | `adlist.ini` + `dynamic_blacklist.txt` |
| `[AdAllow-DNS-Filters] Allow` | 放行 | 999（优先级更高） | `whitelist.ini` + `dynamic_whitelist.txt` |
| `[AdBlock-DNS-Filters] Block Ads (SNI)`（可选） | 拦截 | 1000 | 复用上方的拦截列表 |

放行规则的优先级数字更小（999 < 1000），因此 Cloudflare 会先评估放行规则。即使域名也出现在拦截列表中，已加入允许列表的域名仍会被放行，无需在代码中从拦截列表里扣除允许列表的内容。

脚本还会确保拦截和放行规则合计不超过 Cloudflare Gateway 免费套餐的 **300 个列表**限制。如果来源需要超过 300 个列表，脚本会在进行任何更改前停止。

---

## （可选）使用基于 SNI 的拦截，防止绕过 DNS

普通 DNS 过滤有其局限：如果设备或应用不使用你配置的 DNS 服务器（例如使用自己的 DNS-over-HTTPS，或直接连接 IP 地址），就可能绕过过滤。

SNI（服务器名称指示）是 TLS 握手期间、连接加密之前以明文发送的域名。启用 SNI 过滤后，Gateway 会直接检查 TLS 握手，而不是只依赖 DNS。因此，即使设备绕过了 DNS，对被拦截域名的连接仍可被阻止。

**启用方法：**

1. 将环境变量或 Actions 变量 `ENABLE_SNI_FILTER` 设置为 `true`。
2. 在 Cloudflare Zero Trust 控制面板中，进入 **Settings → Network** 并启用 **Gateway proxy for TCP**。否则规则虽然会创建，但不会生效。
3. 设备必须通过 **WARP 客户端**（Gateway with WARP 模式）连接。仅将 DNS 指向 Cloudflare 不足以让此规则检查流量。

SNI 规则复用 DNS 拦截规则使用的域名列表，不会额外占用列表配额。

---

## 配置

### 1. Fork 此仓库

### 2. 获取 Cloudflare 凭据

- **Account ID** — 可在以下网址中找到：
  `https://dash.cloudflare.com/?to=/:account/workers`

- **API Token** — 在 `https://dash.cloudflare.com/profile/api-tokens` 创建，并授予以下 3 项权限：
  1. `Account › Zero Trust : Edit`
  2. `Account › Account Firewall Access Rules : Edit`
  3. `Account › Access: Apps and Policies : Edit`

### 3. 添加仓库 Secrets

前往 `https://github.com/<username>/Cloudflare-Gateway-DNS-Filter/settings/secrets/actions` 并添加：

| Secret | 值 |
| :--- | :--- |
| `CF_API_TOKEN` | 你的 Cloudflare API Token |
| `CF_IDENTIFIER` | 你的 Cloudflare Account ID |

### 4. 配置列表

**拦截列表** — 编辑 [`lists/adlist.ini`](./lists/adlist.ini)：
```ini
[Ad-Urls]
Adguard = https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
```

**放行列表** — 编辑 [`lists/whitelist.ini`](./lists/whitelist.ini)：
```ini
[Allow-Urls]
MyAllow = https://example.com/my-whitelist.txt
```

两个文件都支持每行一个 URL，或使用 `[Section] key = url` 格式的 INI 文件。

### 5.（可选）通过 GitHub Actions Variables 添加列表

前往 `https://github.com/<username>/Cloudflare-Gateway-DNS-Filter/settings/variables/actions` 并添加：

| 名称 | 值 |
| :--- | :--- |
| `ADLIST_URLS` | 以空格分隔的拦截列表 URL |
| `WHITELIST_URLS` | 以空格分隔的放行列表 URL |
| `DYNAMIC_BLACKLIST` | 额外要拦截的域名（每行一个） |
| `DYNAMIC_WHITELIST` | 额外要放行的域名（每行一个） |
| `ENABLE_SNI_FILTER` | 设置为 `true`，启用额外的基于 SNI 的拦截规则（见上文） |

* 建议将广告列表和允许列表配置在 Actions Variables 中。更新 Fork 后，这些自定义列表不会丢失。

---

## 支持的列表格式

```
# 普通 URL
https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
```
```ini
# INI 格式
[Ad-Urls]
Adguard = https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
```

支持的域名列表格式：hosts 文件、AdBlock/uBlock 语法、纯域名列表。

> **注意：** 请使用 **DNS 过滤列表**，不要使用浏览器扩展过滤列表。浏览器列表包含外观过滤规则，用作 DNS 拦截列表时会产生错误。

---

## 如何在 Termux 中设置？

如需在 **Termux** 上使用此工具，请按以下步骤操作。如果你已熟悉 Python 和基本操作，可以跳过本节。

#### 方法一：

1. 打开 Termux，依次运行以下命令：

```sh
yes | pkg upgrade
yes | pkg install python-pip
yes | pkg install git
git clone https://github.com/<username>/Cloudflare-Gateway-DNS-Filter.git
```

2. 进入克隆的仓库目录：

```sh
cd Cloudflare-Gateway-DNS-Filter
```

3. 编辑 `.env` 文件（必需）：

```sh
nano .env
```

编辑完成后，按 `CTRL + X`，然后按 `Y` 和 `ENTER` 保存。

4. 运行命令上传（更新）DNS 列表：

```sh
python -m cloudflare_gateway run
```

5. 运行命令删除 DNS 列表：

```sh
python -m cloudflare_gateway leave
```

#### 方法二：

1. 在 GitHub 页面点击“Code”按钮，选择“Download ZIP”下载仓库 ZIP 文件。

2. 解压下载的文件。

3. 编辑 `.env`、`lists/adlist.ini`、`lists/whitelist.ini` 等文件中的配置。

4. 打开 Termux，运行以下命令安装 Python 和必要工具：

```sh
yes | pkg upgrade
yes | pkg install python-pip
termux-setup-storage
```

5. 允许 Termux 访问存储空间。

6. 进入解压后的源码目录：

```sh
cd storage/downloads/Cloudflare-Gateway-DNS-Filter-main
```

7. 运行命令上传（更新）DNS 列表：

```sh
python -m cloudflare_gateway run
```

8. 运行命令删除 DNS 列表：

```sh
python -m cloudflare_gateway leave
```

如需解决问题，可参考 [termux-change-repo](https://wiki.termux.com/wiki/Package_Management) 更换 Termux 软件源。

---

## 注意事项

* Cloudflare Gateway Zero Trust 免费套餐的**列表上限**为 300 个（拦截和放行合计），每个列表最多 1,000 个域名，总计最多 300,000 个域名。如果即将超过上限，脚本会自动停止。

* 如果你使用其他脚本上传过列表，请使用该脚本的删除功能，或手动删除这些列表。

* 如需删除此脚本创建的所有列表和规则，请打开 [main.yml](.github/workflows/main.yml) 并修改命令：

```yml
      - name: Cloudflare Gateway Zero Trust
        run: python -m cloudflare_gateway leave
```

---

## 致谢

> 感谢 [@nhubaotruong](https://github.com/nhubaotruong) 的贡献。

> README 由 [@minlaxz](https://github.com/minlaxz) 编写。

🥂🥂 干杯！🍻🍻
