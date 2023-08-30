## 这里罗列了一些可能遇到的常见问题。

1. **socket: operation not permitted** - socket 无权限监听问题

    NextTrace 需要 root 权限才可以运行，若您不想赋予权限或每次都在命令前加 sudo，也可以这样
    - Linux
        ```bash
        sudo setcap cap_net_raw,cap_net_admin+eip ${nexttrace_path}/nexttrace
        ```
    - macOS
        ```shell
        sudo xattr -r -d com.apple.quarantine /path/to/nexttrace
        sudo chown root:admin /path/to/nexttrace
        sudo chmod +sx /path/to/nexttrace
        ```
        如果您是HomeBrew安装，路径大概是 /opt/homebrew/bin/nexttrace

1. **`sudo: command not found` 错误**

    - 切换到root用户执行
    - 自行安装 `sudo` 包

2. **`curl: command not found` 错误**

    - 对于`CentOS7`，使用`yum install curl -y`
    - 对于`CentOS8 / AlamaLinux`，使用`dnf install curl -y`
    - 对于`Debian / Ubuntu`，使用`apt update && apt install curl -y`
    - 如果你不知道用了什么发行版，可以一个个命令试过去，直到不提醒 `command not found`

3. **为什么我的路由跟踪时，只有IP，没有地理位置信息**

   - 请检查你是否输入了正确的地理位置API参数
   - 其中 `ipinfo` 需要 `Token`，如有需要可以使用 `nexttrace -c`自行配置
   - `IP.SB`是`SB Professional Services, LLC.`维护的免费服务，滥用较为严重，经常出现无法查询的问题，这属于正常现象，出现问题时更换API即可

4. **为什么我的路由跟踪等了很久，也没有出现结果**

   - 请检查目前的IP地理位置提供者，如果为 `LeoMoeAPI`，新建 `issue` 并说明当前网络环境，我们会来处理。至于其他提供商，请前往他们的服务支持处理。

5. **`xxxxxxx :cannot execute binary file: Exec format error`**
   
   - 请检查你的系统版本，这大概率是你下载的release文件与你的系统版本不匹配。
   - 通过`uname -a`可以帮你判断目前你使用的系统版本。

6. **`bash: XXXXX nexttrace: Permission denied`**

   - 请检查是否已赋予`nexttrace`可执行权限。

   - 请在命令前加`sudo`或切换到root用户执行。
7. **对于windows用户，如果路由仅显示最后一跳**

   - 请检查防火墙是否放行`nexttrace`ICMP消息。具体可查看[issue #52](https://github.com/sjlleo/nexttrace/issues/52)
8. **对于windows用户，无法找到Nexttrace、无法将Nexttrace识别等类似错误**

   - 请参阅[issue #115](https://github.com/sjlleo/nexttrace/issues/115)

8. **对于Android Termux用户，`DNS resolution failed`等类似错误**
   - 在[stackoverflow的这个问题](https://stackoverflow.com/questions/38959067/dns-lookup-issue-when-running-my-go-app-in-termux)下提供了这样的解决方案：
     > 只需创建/etc/resolv.conf并附加nameserver 8.8.8.8，然后这个问题就会得到解决。

9. **`websocket: bad handshake`等类似错误**

   - 目前本项目官方API在中国大陆部分地区遇到了阻断，您可尝试更换您的网络，调整到无干扰的地区使用。
  
   - 对于v1.1.7-2以及之后的版本新增了对SOCKS5/HTTP代理的支持(配置NEXTTRACE_PROXY环境变量即可)，由于主仓库目前处于refactor中，暂不接受任何新功能的添加，您可以在我的FORK仓库内[下载release](https://github.com/tsosunchia/nexttrace-core/releases)。
       ```bash
       #socks5
       export NEXTTRACE_PROXY=socks5://127.0.0.1:10808
       #http
       export NEXTTRACE_PROXY=http://127.0.0.1:10809
       #with password
       export NEXTTRACE_PROXY=socks5://username:password@127.0.0.1:10808
       ```

   - 或者您可参看此[此issue](https://github.com/sjlleo/nexttrace-core/issues/131#issuecomment-1578311894)并自行搭建我们官方API的反向代理。

   - 若您没有能力自建反向代理，可使用本项目在此时期的临时接口，在运行nexttrace前输入下面这条命令(或保存到~/.bashrc中，这样就不用每次新开终端时重新输入一遍)：
       ```bash
       export NEXTTRACE_HOSTPORT=nexttrace-io-leomoe-api-a0.shop
       此备用域名已被阻断
       ```
