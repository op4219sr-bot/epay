# 彩虹易支付 - Docker 一键部署

## 启动

```bash
cd docker
docker-compose up -d --build
```

启动 4 个容器:

| 容器 | 作用 | 宿主机端口 |
|---|---|---|
| `epay-nginx` | 网关 | **8090** |
| `epay-php` | PHP-FPM 8.1 | (内部 9000) |
| `epay-mysql` | MySQL 5.7 | **3307** |
| `epay-cron` | 定时任务 | - |

## 首次安装

1. 浏览器访问 `http://你的服务器:8090/install/`
2. 数据库填写：
   - 数据库地址：`mysql`（容器内 hostname，**不要填 localhost**）
   - 端口：`3306`
   - 用户名：`epay`
   - 密码：`epaypass`
   - 数据库名：`epay`
   - 表前缀：`pay`（默认）
3. 设置管理员账号密码
4. 安装完成后，**手动**在 epay 项目根目录下创建一个空文件 `install/install.lock`（也可以从宿主机`touch ../install/install.lock`）

## 配置定时任务

1. 登录 epay 后台 → 系统设置 → 找到「监控密钥」(`cronkey`)填一个随机字符串
2. 编辑 `docker/cron/crontab`，把所有 `YOUR_CRON_KEY` 替换成上一步那个值
3. 重启 cron 容器：`docker-compose restart cron`

> 不配置 cron 也能正常收款，但订单清理 / 自动结算 / 通知重试等功能不会自动跑。

## 常用命令

```bash
docker-compose logs -f nginx     # 看 nginx 日志
docker-compose logs -f php       # 看 PHP 错误日志
docker-compose exec mysql mysql -uepay -pepaypass epay   # 进数据库
docker-compose down              # 停止（数据保留）
docker-compose down -v           # 停止+清空数据(谨慎!)
```

## 与 likeshop 同机部署

likeshop 的 docker-compose 占用了宿主机 80 / 3306，这里用了 **8090 / 3307** 错开，可以同机共存。

如果想让 likeshop 和 epay 共用一个 MySQL 实例（节省一个容器），把 `docker-compose.yml` 里的 `mysql` 服务删掉，然后：

1. 登录 likeshop 的 mysql 容器 `docker exec -it likeshop-mysql mysql -uroot -proot`
2. 执行 `CREATE DATABASE epay; CREATE USER 'epay'@'%' IDENTIFIED BY 'epaypass'; GRANT ALL ON epay.* TO 'epay'@'%';`
3. 安装 epay 时数据库地址填 `likeshop-mysql`（并且把 epay 的 nginx/php 容器加入 `likeshop_likeshop` 网络）

## 反向代理 / HTTPS

生产环境强烈建议在前面挂一层 Nginx / Caddy / Traefik 做 HTTPS 终结，把 `8090` 转给一个真实域名，并在 epay 后台 → 系统设置 → 站点地址 里填上那个域名（`https://pay.example.com`）。

likeshop 后台「易支付」配置里的 **网关地址** 也要填这个真实域名，而不是 `http://...:8090`。
