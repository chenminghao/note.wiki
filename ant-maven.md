##ant
是一个将软件编译、测试、部署等步骤联系在一起加以自动化的一个工具，大多用于Java环境中的软件开发。
####安装
` sudo apt-get install ant`

`ant -version`

####使用

进入相应程序中含有build.xml的文件夹，修改相应的JDK版本

`<property name="javac.target" value="1.6" />`

`<property name="javac.source" value="1.6" />`

`ant eclipse`

编译完成后就可以导入eclipse中

导入eclipse注意修改project-properties-java compiler-选择相应的版本

##maven

Maven是一个项目管理工具