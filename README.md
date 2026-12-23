# 袁嘉锶的个人网站

- 根目录 `index.html`：**Meet Jiasi** App 版（主站）
- `web/index.html`：网站版，在自己的域名下打开网址 `你的域名/web/` 即可访问

## 一、上传到 GitHub Pages

1. 登录 GitHub，点右上角 **+ → New repository**。
   - 仓库名：`jiasi-site`（也可以用别的名字）
   - 选 **Public**，然后点 **Create repository**
2. 在新仓库页面点 **uploading an existing file**，把这个文件夹里的**所有文件和 `web` 文件夹**一起拖进去，点 **Commit changes**。
3. 进入仓库的 **Settings → Pages**：
   - Source 选 **Deploy from a branch**
   - Branch 选 **main**，文件夹选 **/(root)**，点 **Save**
4. 等 1–2 分钟后刷新这个页面，上方会显示网站地址，例如
   `https://wennnnndyuan-ux.github.io/jiasi-site/`

## 二、绑定自己的域名（例如 jiasiyuan.com）

1. 在域名商那里购买域名，例如 Namecheap、Cloudflare、Porkbun 或阿里云。
2. 回到仓库 **Settings → Pages → Custom domain**，填入 `jiasiyuan.com`，点 **Save**。
3. 在域名商的 **DNS 设置**里添加以下记录：

   | 类型 | 主机记录 | 值 |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | wennnnndyuan-ux.github.io |

4. DNS 生效通常需要几分钟，最长可能要 24 小时。生效后回到 **Settings → Pages**，勾选 **Enforce HTTPS**。
5. 完成后，`https://jiasiyuan.com` 打开的就是 Meet Jiasi，`https://jiasiyuan.com/web/` 打开的是网站版。

以上 IP 地址以 GitHub 官方文档为准：搜索 “GitHub Pages managing a custom domain”。

## 三、以后怎么更新

在仓库里点开要改的文件，替换或重新上传即可，一两分钟后网站会自动更新。
