gpt 启动异常问题：
使用 conda init 后 依然不能启动 conda activate xxx ，则关闭重启 cmd终端；
依然报错时，执行 set-ExecutionPolicy RemoteSigned  ，重启cmd即可；

pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple

显卡版本命令： nvidia-smi
CUDA Version: 11.7

本地nvidia control panel打开：


进入anaconda环境
1. 查看torch版本
python -c "import torch; print(torch.__version__)"
2. 查看cuda版本
python -c "import torch; print(torch.version.cuda)"


wsl --install
https://learn.microsoft.com/en-us/windows/wsl/install


https://vcpkg.io/en/getting-started.html
https://wiki.analog.com/resources/tools-software/linux-software/building_libiio_for_windows
https://blog.csdn.net/sinat_34486066/article/details/95169376?spm=1001.2101.3001.6650.4&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-4-95169376-blog-129560104.235%5Ev35%5Epc_relevant_yljh&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-4-95169376-blog-129560104.235%5Ev35%5Epc_relevant_yljh&utm_relevant_index=3



conda clean -i
conda clean -a
用户目录下.condarc文件修改源
conda env remove -n xxx


【异常itree】no module named 'tree'
pip install tree

pip install dm-tree

仍然会出现ModuleNotFoundError: No module named 'tree'




再次尝试
pip uninstall tree
pip uninstall dm-tree

pip install --upgrade ray
pip install dm-tree

Working now

# wsl2安装ubuntu
- 安装wsl2并给wsl换源

https://blog.csdn.net/u014792301/article/details/106888202
启动ubuntu-desktop


1-修改配置如下
sudo vi ~/.bashrc
```
export DISPLAY=$(grep -m 1 nameserver /etc/resolv.conf | awk '{print $2}'):0.0 
export XDG_SESSION_TYPE=x11
```
应用新配置
source ~/.bashrc

2-启动xLaunch
input命令：sudo service dbus restart
input命令：gnome-session

# cuda 修改~/.bashrc
export PATH = /usr/local/cuda/bin:$APTH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH

#CUDA神经网络工具包
https://developer.nvidia.com/downloads/compute/cudnn/secure/8.9.1/local_installers/12.x/cudnn-local-repo-ubuntu1804-8.9.1.23_1.0-1_amd64.deb/

