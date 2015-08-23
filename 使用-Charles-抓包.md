#### 安装 Charles：
* 双击 charles-proxy-3.9.2-openjdk.dmg 文件，出现如下图所示界面：

[[http://gulisha.github.io/images/wiki/charles/1.png|width=400px]]
* 将 Charles 拖入 Applications 内即可

#### 配置 Charles 及 网络：
* 打开 Charles，弹出如下界面：

[[http://gulisha.github.io/images/wiki/charles/2.png|width=500px]]
* 点击 Grant Privileges (允许授权)即可打开 Charles 主界面
* 在顶部工作栏中点击 Proxy，入下图所示

    [[http://gulisha.github.io/images/wiki/charles/3.png|width=500px]]    
* 点击后选择 Proxy Settings，配置如下：Port：8888（建议使用8888，避免于其他端口号冲突），打钩 Enable transparent HTTP proxying，点击OK

  [[http://gulisha.github.io/images/wiki/charles/4.png|width=200px]]
[[http://gulisha.github.io/images/wiki/charles/5.png|width=300px]]
* 打开网络偏好设置，查看电脑 IP 地址，如下图，我的IP地址是 192.168.2.108

  [[http://gulisha.github.io/images/wiki/charles/6.png|width=200px]]
[[http://gulisha.github.io/images/wiki/charles/7.png|width=300px]]
* 开打手机的WiFi设置，手动配置HTTP代理（这里以iOS为例），端口号设置与 Proxy Settings 的 Port 一致即可，IP地址输入自己电脑的IP地址，我的IP地址是 192.168.2.108

    [[http://gulisha.github.io/images/wiki/charles/8.png|width=300px]]
[[http://gulisha.github.io/images/wiki/charles/9.png|width=300px]]
* 截止到目前，Charles 以及 WiFi 均配置完成

#### 使用 Charles 抓包：
* 回到 Charles，使用手机打开我们要抓包的软件（爱相机APP），这时会在 Charles 左边的 Structure 中看到一系列 HTTP / HTTPS 的请求，我们只需要注意带有 airtakeapp.com 的请求即可，如下图所示：

    [[http://gulisha.github.io/images/wiki/charles/10.png|width=300px]]        
* 点击进入，看 Charles 的右边，有详细的请求地址、参数、回复等，一般来说开发会告诉我们抓哪个请求的包，例如：开发说要抓URL为 https://a1.airtakeapp.com:443的包，我们找到 airtakeapp.com 下层目录请求 URL 为 https://a1.airtakeapp.com:443 的即可，然后将对应的 Request 及 Response 的截图发给开发即可。如下图所示：

    [[http://gulisha.github.io/images/wiki/charles/11.png|width=400px]]
         

最后，祝大家抓包愉快 ^^

—  by Lisha 

