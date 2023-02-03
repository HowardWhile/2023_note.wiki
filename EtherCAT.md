# EtherCAT

## Etherlab

https://gitlab.com/etherlab.org/ethercat.git

### 安裝

ref:

https://gitlab.com/etherlab.org/ethercat#building-and-installing

https://gitlab.com/etherlab.org/ethercat/-/jobs/artifacts/stable-1.5/raw/pdf/ethercat_doc.pdf?job=pdf > p.91, 9 Installation

https://zhuanlan.zhihu.com/p/573099682

#### 0 環境

硬體是 Intel NUC8i7

作業系統是 ubuntu 22.04

核心訊息 

```shell
uname
5.19.10-rt10 #1 SMP PREEMPT_RT Fri Dec 2 10:36:15 CST 2022 x86_64 x86_64 x86_64 GNU/Linux
```

> 這個核心是我編譯出來的realtime kernel方法可參考
>
>  https://github.com/HowardWhile/2022_note/wiki/Linux#preempt_rt
>
> cyclictest的性能如圖
>
> ![image-20230203094757687](pic/EtherCAT/image-20230203094757687.png)



安裝etherlab需要用到的東西

```shell
sudo apt install git autoconf libtool pkgconf
```

`autoconf`: 執行`.\bootstrap`需要用到

`libtool`: 執行`.\bootstrap`需要用到

`pkgconf`: 執行`.\bootstrap`需要用到包含編譯的工具`make` `g++` ...



#### 1 下載

```shell
cd Downloads
git clone https://gitlab.com/etherlab.org/ethercat.git
```

![image-20230202114516217](pic/Linux/image-20230202114516217.png)

```shell
cd ethercat
git checkout stable-1.5
```

>看起來蠻新的不知道穩定度怎樣2023-02-02

#### 2 配置與編譯

先創建configure腳本

```shell
./bootstrap
```

使用`configure`腳本產生`make`檔

```shell
./configure --disable-8139too --prefix=/opt/etherlab
#./configure --disable-8139too 
```

> 說明書說--prefix的預設值是/opt/etherlab，但是實際上卻跑到/usr/local/etc裡面去了，只好自己打一遍
>
> ![image-20230202171840075](pic/Linux/image-20230202171840075.png)

- 編譯

```shell
make all modules
```



- 安裝

```shell
sudo make modules_install install
sudo depmod
```

完成時執行檔與各總相關的配置就會移動到`/opt/etherlab/`



- 建立鏈結

建立`/opt/etherlab`與系統之間的連結關係

```shell
# 鏈結配置文件
#sudo mkdir /etc/sysconfig/
sudo ln -s /opt/etherlab/etc/sysconfig/ethercat /etc/sysconfig/ 

# 鏈結啟動文件
sudo ln -s /opt/etherlab/etc/init.d/ethercat /etc/init.d/

# 鏈結ethercat指令
sudo ln -s /opt/etherlab/bin/ethercat /usr/local/bin/ethercat
```

- 配置網卡訊息

先查看網卡配置

![image-20230202165325749](pic/Linux/image-20230202165325749.png)



```shell
# For init.d based distro
sudo gedit /etc/sysconfig/ethercat 
# 與 sudo gedit /opt/etherlab/etc/sysconfig/ethercat 一樣的意思
```

```shell
# For systemd based distro
code /opt/etherlab/etc/ethercat.conf
```

```shell
MASTER0_DEVICE="1c:69:7a:02:7d:99"
...
DEVICE_MODULES="generic"
```



- udev設定

```shell
# 
sudo gedit /etc/udev/rules.d/99-EtherCAT.rules
# 輸入這些內容
KERNEL=="EtherCAT[0-9]*", MODE="0664", GROUP="users"
```



#### 3 運行

For init.d based distro

```shell
sudo /etc/init.d/ethercat start
#sudo /etc/init.d/ethercat stop
```

For systemd based distro

```shell
sudo systemctl start ethercat
#sudo systemctl stop ethercat
#sudo systemctl enable ethercat #開機啟動
#sudo systemctl disenable ethercat #取消開機啟動
```



執行後可以看到`/dev/`目錄出現`EtherCAT0`

![image-20230202174353600](pic/Linux/image-20230202174353600.png)




# [Home](Home)