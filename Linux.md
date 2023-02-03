# Linux





## 快照的工具

https://iter01.com/448946.html
https://ost.51cto.com/posts/97

```shell
sudo apt install timeshift
```


## 常用的指令



```shell
sudo apt install htop stress glmark2 git net-tools nmap
```


## 家目錄資料夾的語言改英文
https://blog.jaycetyle.com/2018/06/ubuntu-home-folder-lang/
https://developer.aliyun.com/article/572028

```shell
export LANG=en_US
xdg-user-dirs-gtk-update
```

同意切換成資料夾路徑名稱
重新啟動後會提示改回中文路徑記得選不同意勾選不再提醒

## GRUB 選單怎麼切換回去

https://askubuntu.com/questions/381613/how-to-return-from-grub-prompt-to-the-grub-menu

開機時連按Esc可以跳到切換Kernel的畫面，但是時常會按太快跳到GRUB的命令列...

鍵入「normal」，按下 Enter，然後重複按 Esc 直到菜單顯示。此時按 Esc 不會使你降至 grub 命令提示符（因此不用擔心按太多次）。



## 其他的桌面環境

https://www.eet-china.com/mp/a10976.html



## Ubuntu 22.04打注音

https://ivonblog.com/posts/ubuntu-fcitx5/



## Realtime測試

``` shell
# sudo apt install rt-tests
sudo cyclictest -l 100000 -Sp 99
```
顯示卡壓力測試
```shell
#sudo apt install glmark2
glmark2 --run-forever
```
CPU RAM 硬體 壓力測試
```shell
#sudo apt install stress
stress --cpu 8 --io 4 --vm 8 --vm-bytes 384M
```


## cyclictest & histogram

https://www.osadl.org/Create-a-latency-plot-from-cyclictest-hi.bash-script-for-latency-plot.0.html

建立一個`cyclictest-hist-plot.sh`
```shell
#!/bin/bash

# 1. Run cyclictest
sudo cyclictest -l ${1-10000} -m -Sp99 --policy=fifo -h ${2-400}  -q >output

# 2. Get maximum latency
max=`grep "Max Latencies" output | tr " " "\n" | sort -n | tail -1 | sed s/^0*//`

# 3. Grep data lines, remove empty lines and create a common field separator
grep -v -e "^#" -e "^$" output | tr " " "\t" >histogram

# 4. Set the number of cores, for example
cores=`nproc`

# 5. Create two-column data sets with latency classes and frequency values for each core, for example
for i in `seq 1 $cores`
do
  column=`expr $i + 1`
  cut -f1,$column histogram >histogram$i
done

# 6. Create plot command header
echo -n -e "set title \"Latency plot\"\n\
set terminal png\n\
set xlabel \"Latency (us), max $max us\"\n\
set logscale y\n\
set xrange [0:*]\n\
set yrange [0.8:*]\n\
set ylabel \"Number of latency samples\"\n\
set output \"plot.png\"\n\
plot " >plotcmd

# 7. Append plot command data references
for i in `seq 1 $cores`
do
  if test $i != 1
  then
    echo -n ", " >>plotcmd
  fi
  cpuno=`expr $i - 1`
  if test $cpuno -lt 10
  then
    title=" CPU$cpuno"
   else
    title="CPU$cpuno"
  fi
  echo -n "\"histogram$i\" using 1:2 title \"$title\" with histeps" >>plotcmd
done

# 8. Execute plot command
gnuplot -persist <plotcmd

# 9. Clean temporary file
rm histogram
for i in `seq 1 $cores`
do
 rm histogram$i
done
rm plotcmd
```

使用範例
``` shell
cyclictest-hist-plot.sh 
cyclictest-hist-plot.sh 5000 # 5000次循環 (預設值10000)
cyclictest-hist-plot.sh 5000 8 # 8執行緒 (預設值4)
cyclictest-hist-plot.sh 5000 8 10000 # 統計的最大延遲時間 (預設值400 以微秒為單位)
```


# [Home](Home)