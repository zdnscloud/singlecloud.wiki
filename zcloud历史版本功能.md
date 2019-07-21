产品分两个大模块，k8s核心功能与外围组件功能  

# zcloudv2.0定义功能如下 #
## v2.0 k8s核心功能列表 ##

## v2.0 外围组件功能列表 ##
1、helm支持  
   支持UI操作与配置，包含流行的模版 

# zcloudv1.0定义功能如下 #  

## v1.0 k8s核心功能列表 ##  
1、集群管理、节点调整  
2、存储支持lvm、ceph，在UI支持存储的动态可配置与展示  
3、deployment、statefulset、job、cronjob、deamonset、configmap、Secrets  
4、网络IP资源支持查看  
5、服务链支持查看服务列表  
6、deployment、statefulset、deamonset、cronjob支持升级与回滚  
7、支持配置修改后自动加载  
8、多用户支持、资源配额mem大小、cpu数量、pvc大小支持  
9、集群事件、容器日志、容器命令行、集群命令行  

## v1.0 外围组件功能列表 ##  
1、统一认证登录  
   对接cas标准接口，授权登录。  
2、监控、告警系统  
   对cpu、mem、disk、节点掉线等发出告警  
3、镜像仓库   
4、资源申请、审核、分配流程支持  