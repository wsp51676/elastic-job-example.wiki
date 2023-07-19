
###1.引入依赖

dependency
            <groupId>com.dangdang</groupId>
            <artifactId>elastic-job-lite-core</artifactId>
            <version>2.1.5</version>
 /dependency
 dependency
            <groupId>com.dangdang</groupId>
            <artifactId>elastic-job-lite-spring</artifactId>
            <version>2.1.5</version>
 /dependency

###2.配置定时任务类，继承SimpleJob接口；elasticjob还支持dataflow和script等功能
@Slf4j
@Component("mySimpleJob")
public class MySimpleJob implements SimpleJob {

    @Override
    public void execute(ShardingContext shardingContext) {
        System.out.println("第一个任务===分片成功");
        log.info(String.format("Thread ID: %s, 作业分片总数: %s, " +
                "当前分片项: %s.当前参数: %s," +
                "作业名称: %s.作业自定义参数: %s"
            ,
            Thread.currentThread().getId(),
            shardingContext.getShardingTotalCount(),
            shardingContext.getShardingItem(),
            shardingContext.getShardingParameter(),
            shardingContext.getJobName(),
            shardingContext.getJobParameter()
        ));

    }
}

###3.新建zookeeper和任务的相关依赖配置

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:reg="http://www.dangdang.com/schema/ddframe/reg"
       xmlns:job="http://www.dangdang.com/schema/ddframe/job"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                        http://www.springframework.org/schema/beans/spring-beans.xsd
                        http://www.dangdang.com/schema/ddframe/reg
                        http://www.dangdang.com/schema/ddframe/reg/reg.xsd
                        http://www.dangdang.com/schema/ddframe/job
                        http://www.dangdang.com/schema/ddframe/job/job.xsd
                        ">
    <!--配置作业注册中心 -->
    <reg:zookeeper id="regCenter" server-lists="${regCenter.serverList}" namespace="${regCenter.namespace}"
                   base-sleep-time-milliseconds="1000" max-sleep-time-milliseconds="3000" max-retries="3"/>

    <!-- 配置作业 -->
<!--    <bean id="mySimpleThirdJob" class="com.huawei.govern.schedule.job.MySimpleThirdJob"/>-->

    <job:simple id="mySimpleThirdJob" job-ref="mySimpleThirdJob"
                description="simple third job"
                registry-center-ref="regCenter" cron="0/3 * * * * ?" sharding-total-count="3"
                sharding-item-parameters="0=A,1=B,2=C"/>
    <job:simple id="mySimpleSecondJob" job-ref="mySimpleSecondJob"
                description="simple third job"
                registry-center-ref="regCenter" cron="0/3 * * * * ?" sharding-total-count="3"
                sharding-item-parameters="0=A,1=B,2=C"/>
    <job:simple id="mySimpleJob" job-ref="mySimpleJob"
                description="simple third job"
                registry-center-ref="regCenter" cron="0/3 * * * * ?" sharding-total-count="3"
                sharding-item-parameters="0=A,1=B,2=C"/>

</beans>

###4.启动类上引入3中的xml配置
@ImportResource(locations = {"classpath:schedule-job.xml"})

###5.在yml中配置zk的相关配置
regCenter:
  serverList: localhost:2181
  namespace: springboot_elasticjob_wsp

###6.下载控制台，可以使用已经fork下来的elastic-job-lite-console；解压开bin目录下windows下双击start.bat;bash下执行start.sh启动控制台

###7.输入控制台的ip:port;展示http://127.0.0.1:8899/# ；密码是root/root

###8.zk的windows配置启动单机可以参考:我下载的是3.8.2
https://blog.csdn.net/weixin_48526216/article/details/126689548

###9.编写注解执行elastice处理
https://www.freesion.com/article/4193818630/