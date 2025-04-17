Welcome to the OpenWrtBuildAny wiki!
 # 小白的自述：
 # 1.安装本地依赖，系统ubuntu22.04
LEDE的建议：
apt-get update
sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison build-essential \
bzip2 ccache clang cmake cpio curl device-tree-compiler flex gawk gcc-multilib g++-multilib gettext \
genisoimage git gperf haveged help2man intltool libc6-dev-i386 libelf-dev libfuse-dev libglib2.0-dev \
libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses5-dev libncursesw5-dev libpython3-dev \
libreadline-dev libssl-dev libtool llvm lrzsz msmtp ninja-build p7zip p7zip-full patch pkgconf \
python3 python3-pyelftools python3-setuptools qemu-utils rsync scons squashfs-tools subvers
 ## 1-1.openwrt官方的建议：
sudo apt-get install binutils bzip2 diff find flex gawk gcc-6+ getopt grep install libc-dev libz-dev
make4.1+ perl python3.7+ rsync subversion unzip which
 # 2.拉取源代
输入代码：git clone (openwrt的源码，注意空格)，b指定的分支，没有指定tag，如要tag,用-b v24.10.0
a.git clone https://www.github.com/openwrt/openwrt -b openwrt-24.10
b.这是用代理来克隆，目前失效，去找找“github加速“
git clone https://www.bgithub.xyz/openwrt/openwrt -b openwrt-24.10
c.LEDE L大的源码
git clone https://github.com/coolsnowwolf/lede.git 
d.南京大学的镜像，速度好，不用代理
git clone https://git.nju.edu.cn/nju/openwrt.git
结果提示：
正在克隆到lede........
    .
e.切换分支，一般选择最新的稳定版本：
下载克隆后在目录openwrt或lede下使用：
 git branch -a#没用过
 这是切换到 v24.10.0稳定版的方法，适用yml，语法稍微调整
 git tag
 git checkout v24.10.0

.   
 # 5、进入源码目录
输入代码：cd lede或openwrt
6、添加部分插件
添加部分插件源，以添加Helloword插件为例，不需要的可跳过这步。

 # 6.1、修改lede目录下feeds默认配置
进源码目录lede或openwrt双击打开feeds.conf.default
或
输入代码：vi feeds.conf.default
小技巧：按i进行编译，拷贝进去后esc退出编译，注意前面没有#号，输入:wq回车退出 *前面没有#为可执行，前面有 #为不可执行。
 # 6.2、追加源地址
所在的目录下执行
a.sed -i "/helloworld/d" "feeds.conf.default"
echo "src-git helloworld https://github.com/fw876/helloworld.git" >> "feeds.conf.default"

b.输入代码：src-git helloworld (hellowrld插件地址，注意空格)
 c.sed -i '$a src-git smpackage https://github.com/kenzok8/small-package' feeds.conf.default
d.sed -i '$a src-git smopenwrt https://github.com/kenzok8/openwrt-packages' feeds.conf.default
e.sed -i '$a src-git sm https://github.com/kenzok8/small' feeds.conf.default
f.src-git smailpackages https://github.com/kenzok8/small-package.git
e.或copy下面的内容到feeds.conf.defaulte,注意不能同名。
src-git kenzo https://github.com/kenzok8/openwrt-packages
src-git small https://github.com/kenzok8/small.git
src-git nas https://github.com/linkease/nas-packages.git
src-git passwall https://github.com/xiaorouji/openwrt-passwall.git;main
src-git passwall_packages https://github.com/xiaorouji/openwrt-passwall-packages.git;main
src-git helloworld https://github.com/fw876/helloworld.git    
src-git diskman https://github.com/lisaac/luci-app-diskman.git.
src-git opentopd  https://github.com/sirpdboy/sirpdboy-package#包含poweroff,advance       set,filemange.fileassistan等 
f.别样的加添单一个软件方法 #不好用
   git clone https://github.com/sirpdboy/luci-app-partexp.git package/luci-app-partexp


git clone https://github.com/jerrykuku/lua-maxminddb.git  #git lua-maxminddb 依赖

git clone https://github.com/jerrykuku/luci-app-vssr.git  
 # 7.在进行update -a 前设置环境。
受限于国内的访问国际互联网的环境中，feeds update这一步特别容易失败。可以通过以下几条方式来提高成功率： 
git config --global http.postBuffer 524288000 
git config --global http.lowSpeedLimit 1000
 git config --global http.lowSpeedTime 600 
以上配置的含义为：配置git缓冲区为500M，配置git访问超时的条件为：速率小于1KB/s，且持续600秒
  a.如果要 清除 git config --global –unset-all
   git config --global -edit

 # 6.3、删除旧配置
在进行二次编译时要用
输入代码：rm -rf ./tmp && rm -rf .config
 # 6.4、清理 feeds

输入代码：./scripts/feeds clean
 # 7、更新Feeds
输入代码：./scripts/feeds update -a
8、安装Feeds
输入代码：./scripts/feeds install -a
安装单个软件包./scripts/feeds install *....
 # 9、进入编译配置菜单
make defconfig
先行下载完整的依赖和包
或
make downlad完整的依赖
输入代码：make menuconfig
 # 10.这几个必选：用于luci管理图形
luci-collent-luci
luci-module-transtion-chines-zh-cn
luci-collention-opkg
命令终端：
temnid-ttyd
luci-app-ttyd
select----save---exit
 # 生成的.config是隐藏文件，更名后上传到github的目录下就可使用
 # 关于时区等修改，用file大法。
在github下创建一个对应目录如：files/etc/config/wireless
将无线网卡的设置按固件的格式内容copy进去，actions时就在yml里替换原始文件了。
最后将二个文件上传到github目录，执行action的ymal,等1-2小时
时区修改package/base-files/files/bin/config_generate
    generate_static_system() {
    lan) ipad=${ipaddr:-"192.168.10.1"} ;;#修改ip为192.168.10.1
generate_static_system() {
uci -q batch <<-EOF
delete system.@system[0]
add system system
set system.@system[-1].hostname='LEDE'
set system.@system[-1].timezone='CST-8'#正八区
set system.@system[-1].zonename='Asia/Shanghai'#这句话要加上，不然还是UTC

set system.@system[-1].timezone='CST-8' 
set::::sed -i -e "s/set system\.@system$-1$\.zonename='UTC'/set system\.@system$-1$\.timezone='CST-8'/" \
       -e "a\set system.@system[-1].zonename='Asia/Shanghai'" package/base-files/files/bin/config_generate


 # 9.1、进入编辑器
注意窗口大小，如果有报错，大概率是因为你的窗口太小，拉大点，不然不够显示编译窗口的。


 # 11.仅x86小主机有效：
编译丰富插件时，建议修改下面两项默认大小，留足插件空间。（ x86/64 ）！！！

进入 Target Images
Target Images ---> (16) Kernel partition size (in MB) 默认是 (16) 建议修改 (256)

Target Images ---> (160) Root filesystem partition size (in MB) 默认是 (160) 建议修改 (512)
 # 9.3、支持ipv6
进入Extra packages
进入 Extra packages —— ipv6helper
 # 9.4、LuCI编译插件（重点）
选择LuCI目录
选择Applications选择插件
Applications 目录下按照需要配置插件，可参照恩山OpenWrt 编译 LuCI -> Applications 添加插件应用说明-L大这篇文章选择插件。

选项操作：使用空格键选择： * 代表编入固件，M 表示编译成模块或者IPK包，空 不编译 。
]10、下载dl库（速度很慢，需耐心等待）
输入代码：make -j8 download V=s
 # 11、开始编译
输入代码： make -j1 V=s
-j1 后面是线程数。第一次编译推荐用单线程以后可以使用make -j$(($(nproc) + 1)) V=s。
编译完成
编译完成后文件存在根目录lede-bin-targets-x86-64文件夹内。

 # 总结
由于网络原因我单线程编译了4个小时，正常应该在2.5-3个小时编译完成，二次编译使用命令make -j$(($(nproc) + 1)) V=s ，可在20分钟左右完成编译，二次编译详情可关注下一篇文章。
