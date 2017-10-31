mac 用jmeter 3.2 - 3.3时，遇到问题，不支持java 9，因此将本机上的java 卸载，重装1.8，安装完成。成功
1.卸载java 9:
sudo rm -rf /Library/Java/JavaVirtualMachines/jdk-9.jdk
sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin 
sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefPane 
sudo rm -fr ~/Library/Application\ Support/Java
2.下载1.8 界面化安装，完成，成功