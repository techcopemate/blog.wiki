http://blog.csdn.net/zzban/article/details/9120961


特别是：
修改amavis配置文件/etc/amavis/conf.d/15-content_filter_mode
    1) 去掉里面的注释（目的：check病毒和垃圾邮件）
    2) 重启amavis
/etc/init.d/amavis restart
