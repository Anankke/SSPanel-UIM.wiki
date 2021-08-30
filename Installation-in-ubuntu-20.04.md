## Install `LEMP`
請首先用 `sudo -i` 命令切換到 `root` 權限，再往下進行。

```
apt update -y
apt upgrade -y
apt install -y nginx-extras mysql-server python3 python-is-python3 php-fpm
sleep 2
apt install -y php-fpm php-mysql php-curl php-gd php-mbstring php-xml php-xmlrpc php-zip php php-json php-bz2 php-bcmath
```

## **部署 SSPanel 魔改版**

请自行将以下所有的 `sspanel` 替换为你想要的文件夹名称。

### **0x41 安装网站程序**

```
cd /var/www/
mkdir sspanel
cd sspanel
chmod -R 755 ${PWD}
chown -R www-data:www-data ${PWD}
git clone -b dev https://github.com/Anankke/SSPanel-Uim.git ${PWD}
git config core.filemode false
wget https://getcomposer.org/installer -O composer.phar
php composer.phar
php composer.phar install

```

### **0x42 配置 nginx 配置文件**

移除默認配置文件 default 。
```
mv /etc/nginx/sites-enabled/default /nginx-default
```

在 `/etc/nginx/conf.d/sspanel.conf` 文件中写入以下参考配置：

```
server {
        listen 80;
        listen [::]:80;
        root /var/www/sspanel/public; # 改成你自己的路径
        index index.php index.html;
        server_name sspanel.host; # 改成你自己的域名

        location / {
            # 伪静态代码
            try_files $uri /index.php$is_args$args;
        }

        location~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/run/php/php7.4-fpm.sock;
        }
}
```

添加完成后使用命令 `nginx -t` 檢查，無誤後用命令 `systemctl restart nginx` 重启 Nginx。

至此 Nginx 配置完成。

### **0x43 创建并导入数据库**

```
mysql -u root -p
mysql>CREATE DATABASE sspanel;
mysql>use sspanel;
mysql>source /var/www/sspanel/sql/glzjin_all.sql;
mysql>source /var/www/sspanel/sql/gconfig.sql;

mysql>CREATE USER 'sspanel'@'localhost' IDENTIFIED BY 'password';
mysql>GRANT ALL PRIVILEGES ON *.* TO 'sspanel'@'localhost' WITH GRANT OPTION;

mysql>exit
```

### **0x44 修改 sql 模式**
> 這一步必須做，否則會出現 500 錯誤黑屏。

給 `/etc/mysql/mysql.conf.d/mysqld.cnf` 文件末尾追加一行 `sql_mode = ""` 。
```
sed -i '$asql_mode = ""\n' /etc/mysql/mysql.conf.d/mysqld.cnf
```
然後重啓 mysql 服務
```
systemctl restart mysql
```

### **0x44 配置网站程序**

```
cd /var/www/sspanel/
cp config/.config.example.php config/.config.php
cp config/appprofile.example.php config/appprofile.php
vi config/.config.php
```

请按照自己的需求修改 config/.config.php，配置项比较多可以以后再改。为了下一步的正确执行请先务必确保数据库连接信息正确。

虽然并未完成所有配置，但是这个时候网站就可以打开了。

### **0x45 创建管理员并同步用户**

依次执行以下命令：

```
php xcat User createAdmin
php xcat User resetTraffic
php xcat Tool initQQWry
php xcat Tool initdownload
php xcat update
```

> 如果创建管理员出错请检查 `config/.config.php` 中的数据库连接信息。

### **0x46 配置定时任务**

执行 `crontab -e` 命令，添加以下四条：

```
30 22 * * * php /var/www/sspanel/xcat SendDiaryMail
0 0 * * * php -n /var/www/sspanel/xcat Job DailyJob
*/1 * * * * php /var/www/sspanel/xcat Job CheckJob
```

如果需要自动备份，可模仿以下两例，自行添加一条。

每 20 分钟备份 1 次（若间隔大于 60 分钟看下个例子）：

```
*/20 * * * * php -n /var/www/sspanel/xcat Backup simple
```

每 20 小时备份 1 次（若间隔大于 24 小时请学会熟练使用搜索引擎）：

```
0 */20 * * * php -n /var/www/sspanel/xcat Backup simple
```

如果需要财务报表，可选添加以下三条：

```
5 0 * * * php /var/www/sspanel/xcat FinanceMail day
6 0 * * 0 php /var/www/sspanel/xcat FinanceMail week
7 0 1 * * php /var/www/sspanel/xcat FinanceMail month
```

如果需要检测被墙，需要添加：

```
*/1 * * * * php /var/www/sspanel/xcat DetectGFW
```

如果要用到 radius，需要添加下面这三条：

```
*/1 * * * * php /var/www/sspanel/xcat SyncRadius synclogin
*/1 * * * * php /var/www/sspanel/xcat SyncRadius syncvpn
*/1 * * * * php -n /var/www/sspanel/xcat SyncRadius syncnas
```
