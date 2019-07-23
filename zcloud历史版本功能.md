
# zcloudv2.0定义功能如下 #
修复bug  
1、集群可用资源获取，有时cpu和内存获取不到  
2、资源使用情况展示只计算worker节点即可  
新功能  
1、helm支持  
2、rust重写vanguard替换coredns    
3、Workload增加升级与回滚  
4、增加全局设置功能（global dns、k8s拉取镜像的仓库地址、配置统一认证地址）  
5、增加链接跳转镜像仓库管理、监控  
6、命名空间资源使用概览，包含cpu,mem,disk  
7、zcloud权限分为两种角色，一种是集群管理员，全功能可用。一种是普通用户，允许使用helm商店与namespaces下的功能，其它不允许查看、修改、编辑。目前普通用户也可以获取集群状态、节点列表、网络、存储，这个需要屏蔽    
8、集成thanos做多集群监控  
9、对节点增加cordon uncordon drain支持  
 
# zcloudv1.0定义功能如下 #   
1、集群管理、节点调整  
2、存储支持lvm、ceph，在UI支持存储的动态可配置与展示  
3、deployment、statefulset、job、cronjob、deamonset、configmap、Secrets  
4、网络IP资源支持查看  
5、服务链支持查看服务列表  
6、deployment、statefulset、deamonset、cronjob支持升级与回滚  
7、支持配置修改后自动加载  
8、多用户支持、资源配额mem大小、cpu数量、pvc大小支持  
9、集群事件、容器日志、容器命令行、集群命令行    
10、统一认证登录  
   对接cas标准接口，授权登录。  
11、监控、告警系统  
   对cpu、mem、disk、节点掉线等发出告警  
12、镜像仓库   
13、资源申请、审核、分配流程支持  