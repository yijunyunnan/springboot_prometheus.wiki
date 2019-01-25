## springboot2 + prometheus +grafana 集成监控

* __简介__ :

springboot2 + prometheus +grafana,能在不入侵系统代码的情况下,正常的监控应用功能.应用效果:<http://10.16.206.216:3000/d/9hMyp_wik/product?orgId=1>

### 1.springboot2集成prometheus

* 引入依赖

```
compile group: 'io.micrometer', name: 'micrometer-registry-prometheus', version: '1.0.6'
compile('org.springframework.boot:spring-boot-starter-actuator')
```

* 项目配置文件yml增加配置:

```
management:
  metrics:
    export:
      prometheus:
        enabled: true
        step: 1m
        descriptions: true
  web:
    server:
      auto-time-requests: true
  endpoints:
    prometheus:
      id: springmetrics
    web:
      exposure:
        include: health,info,env,prometheus,metrics,httptrace,threaddump,heapdump,springmetrics
```

* 集成完毕,查看效果:<localhost:port/actuator/prometheus>

```
# HELP process_start_time_seconds Start time of the process since unix epoch.
# TYPE process_start_time_seconds gauge
process_start_time_seconds 1.548312102676E9
# HELP tomcat_global_sent_bytes_total  
# TYPE tomcat_global_sent_bytes_total counter
tomcat_global_sent_bytes_total{name="http-nio-9091",} 6.7771966E7
# HELP tomcat_threads_busy  
# TYPE tomcat_threads_busy gauge
tomcat_threads_busy{name="http-nio-9091",} 1.0
# HELP tomcat_servlet_error_total  
# TYPE tomcat_servlet_error_total counter
tomcat_servlet_error_total{name="default",} 0.0
# HELP tomcat_cache_hit_total  
# TYPE tomcat_cache_hit_total counter
tomcat_cache_hit_total 0.0
# HELP logback_events_total Number of error level events that made it to the logs
# TYPE logback_events_total counter
logback_events_total{level="error",} 0.0
logback_events_total{level="warn",} 3.0
logback_events_total{level="info",} 339.0
logback_events_total{level="debug",} 0.0
logback_events_total{level="trace",} 0.0
# HELP tomcat_sessions_created_total  
# TYPE tomcat_sessions_created_total counter
tomcat_sessions_created_total 0.0
# HELP jvm_gc_max_data_size_bytes Max size of old generation memory pool
# TYPE jvm_gc_max_data_size_bytes gauge
jvm_gc_max_data_size_bytes 8.9653248E7
# HELP jvm_buffer_total_capacity_bytes An estimate of the total capacity of the buffers in this pool
# TYPE jvm_buffer_total_capacity_bytes gauge
jvm_buffer_total_capacity_bytes{id="direct",} 81920.0
jvm_buffer_total_capacity_bytes{id="mapped",} 0.0
# HELP tomcat_global_error_total  
# TYPE tomcat_global_error_total counter
tomcat_global_error_total{name="http-nio-9091",} 0.0
# HELP tomcat_sessions_active_max  
# TYPE tomcat_sessions_active_max gauge
tomcat_sessions_active_max 0.0
# HELP bigdata_timer_seconds_max  
# TYPE bigdata_timer_seconds_max gauge

```

### 2.prometheus安装与配置

* 下载地址:https://prometheus.io/download/

| File name                                                    | OS      |
| ------------------------------------------------------------ | ------- |
| [prometheus-2.7.0-rc.1.darwin-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v2.7.0-rc.1/prometheus-2.7.0-rc.1.darwin-amd64.tar.gz) | darwin  |
| [prometheus-2.7.0-rc.1.linux-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v2.7.0-rc.1/prometheus-2.7.0-rc.1.linux-amd64.tar.gz) | linux   |
| [prometheus-2.7.0-rc.1.windows-amd64.tar.gz](https://github.com/prometheus/prometheus/releases/download/v2.7.0-rc.1/prometheus-2.7.0-rc.1.windows-amd64.tar.gz) | windows |

* 配置文件: `prometheus.yml ` 

```
# my global config
global:
  scrape_interval:     15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
      # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
    - targets: ['localhost:9090']
    
  - job_name: 'spring'
    metrics_path: '/actuator/prometheus'
    static_configs:
    - targets: ['127.0.0.1:9091']
```

* 启动`prometheus`

  Windows版:`prometheus.exe`

  LInux版:`nohup sudo ./prometheus --config.file="prometheus.yml" &`

* 查看效果

  访问`prometheus` :<http://localhost:9090/graph> 

  正式`prometheus` :<http://10.32.131.87:9090/graph> 

```
选择-insert metric at cursor - 下拉选
点击 Execute
在Console中可查看Element和Value
```

至此,prometheus的配置和安装已经完成.

### 3.grafana的安装与配置

* 下载地址:<https://grafana.com/grafana/download> 

Linux:        `wget`  <https://dl.grafana.com/oss/release/grafana-5.4.3.linux-amd64.tar.gz>  

​	           `tar`  -zxvf grafana-5.4.3.linux-amd64.tar.gz  

Windows: `wget`  <https://dl.grafana.com/oss/release/grafana-5.4.3.windows-amd64.zip> 

​		  `unzip`  grafana-5.4.3.windows-amd64.zip  

* 启动

Linux :  `./  grafana-server` 

Windows : `grafana-server.exe` 

* 访问`grafana` :http://localhost:3000/login    用户名:admin/密码:admin

* 访问正式的`grafana` :<http://grafana.light.fang.com/> 

* grafana连接prometheus: 点击`Configuration` (齿轮图标),选择`Data Source` ,点击`Add data source` ,选择`prometheus` 数据源,填写URL

* 添加Dashboard:点击`Create` (+号图标),选择`Import` ,点击`upload .json File`,选取从官网下载的Dashboard模板,下载地址:<https://grafana.com/dashboards>,不同的模板展示不同的效果.

  例如:`1-node-exporter-0-16-0-17-for-prometheus_rev7.json`

  ```
  {
    "__inputs": [
      {
        "name": "DS_PROMETHEUS_111",
        "label": "prometheus",
        "description": "",
        "type": "datasource",
        "pluginId": "prometheus",
        "pluginName": "Prometheus"
      }
    ],
    "__requires": [
      {
        "type": "grafana",
        "id": "grafana",
        "name": "Grafana",
        "version": "5.4.2"
      },
      {
      ......
  ```

  

![](https://images-1252320690.cos.ap-guangzhou.myqcloud.com/image.jpg)

### 4.springboot添加自定义指标

* 配置切面: 

  在conf目录下添加`LogAspect.java` 文件,内容如下:

  ```
      @Autowired
      MetricsRegistry metricsRegistry;
      //dao的切入点
      @Pointcut("execution(* com.fang.bigdata.springcloudbasicpkg.dao.*Mapper.*(..))")
      public void daoPointcut() {
      }
      //dao的切面
      @Around("daoPointcut()")
      public Object aroundDao(ProceedingJoinPoint pjp) throws Throwable {
          Signature s = pjp.getSignature();
          MethodSignature ms = (MethodSignature) s;
          Method m = ms.getMethod();
          Date d1 = new Date();
          Object object = pjp.proceed();
          Date d2 = new Date();
          long timeLong = d2.getTime() - d1.getTime();
  
          //从堆栈信息中获取联动的controller和service
          String controllerName = "";
          String controllerMethod = "";
          String serviceName = "";
          String serviceMethod = "";
          Throwable ex = new Throwable();
          StackTraceElement[] stackTrace = ex.getStackTrace();
          if (stackTrace != null) {
              for (int i = 0; i < stackTrace.length; i++) {
                  if (stackTrace[i].getClassName().contains("controller") && !stackTrace[i].getClassName().contains("$")) {
                      controllerName = stackTrace[i].getClassName();
                      controllerMethod = stackTrace[i].getMethodName();
                  } else if (stackTrace[i].getClassName().contains("service") && !stackTrace[i].getClassName().contains("$")) {
                      serviceName = stackTrace[i].getClassName();
                      serviceMethod = stackTrace[i].getMethodName();
  
                  }
  
              }
          }
          //从堆栈信息中获取联动的controller和service  end
          try {
              metricsRegistry.processCollectResult(controllerName, controllerMethod, serviceName, serviceMethod, pjp.getTarget().getClass().getName(), m.getName(), ((int) (timeLong)));
          } catch (Exception e) {
              e.printStackTrace();
          }
          return object;
      }
  ```

* prometheus 收集并暴露自定义的指标

  在conf目录下添加`MetricsRegistor.java` 文件,内容如下:

```
public class MetricsRegistry {
    @Autowired
    MeterRegistry meterRegistry;

    public void processCollectResult(String controllerName, String controllerMethod,String serviceName, String serviceMethod, String daoName, String daoMethod, Integer second) throws Exception {
        //收集并暴露指标
        Timer timer = meterRegistry.timer("bigdata.timer", "controllermethod", controllerMethod, "controllername", controllerName, "servicename",serviceName,"servicemethod",serviceMethod,"daoname",daoName,"daomethod",daoMethod);
        timer.record(second, TimeUnit.MILLISECONDS);
    }
}
```

* 启动项目,检查效果

访问<127.0.0.1:9090/graph> 

此时查询下拉选中应该有以下三个选项:

```
bigdata_timer_seconds_count
bigdata_timer_seconds_max
bigdata_timer_seconds_sum
```

### 5.grafana添加自定义指标

* 配置Dashboard.json文件

```
//此处为展示下拉选的配置
{
        "allValue": null,
        "current": {
          "text": "federate",
          "value": "federate"
        },
        "datasource": "${DS_LOCALHOST}",//动态选择数据源
        "hide": 0,
        "includeAll": false,
        "label": "daomethod",
        "multi": false,
        "name": "daomethod",
        "options": [],
        "query": "label_values({job=\"$job\", instance=\"$instance\",controllername=\"$controllername\",controllermethod=\"$controllermethod\",servicename=\"$servicename\",servicemethod=\"$servicemethod\",daoname=\"$daoname\"},daomethod)",//联动的查询条件,例如筛选了controller中的test方法,则在service中只能选择到test方法
        "refresh": 2,
        "regex": "",
        "sort": 0,
        "tagValuesQuery": "",
        "tags": [],
        "tagsQuery": "",
        "type": "query",
        "useTags": false
      },
```

```
//此处为添加图表框的配置
{
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": "${DS_LOCALHOST}",//动态选择数据源
      "fill": 1,
      "gridPos": {
        "h": 7,
        "w": 6,
        "x": 0,
        "y": 5
      },
      "id": 111,//此处id不可重复
      "legend": {
        "avg": false,
        "current": true,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": true
      },
      "lines": true,
      "linewidth": 1,
      "links": [],
      "nullPointMode": "null",
      "percentage": false,
      "pointradius": 5,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "bigdata_timer_seconds_sum{job=\"$job\", instance=\"$instance\",controllername=\"$controllername\",controllermethod=\"$controllermethod\"}/bigdata_timer_seconds_count{job=\"$job\", instance=\"$instance\",controllername=\"$controllername\",controllermethod=\"$controllermethod\"}",    //查询条件,根据prometheus暴露的指标进行展示
          "format": "time_series",
          "intervalFactor": 1,
          "legendFormat": "HTTP -AVG",
          "refId": "A"
        }
      ],
      "thresholds": [],
      "timeFrom": null,
      "timeShift": null,
      "title": "Request_average_time_controller",//标题名称
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {//x轴
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [//y轴
        {
          "decimals": null,
          "format": "ms",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": "0",
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
```

* 重复之前添加dashboard的步骤

展示效果:<http://10.16.206.216:3000/d/teuCV38il/test?refresh=30s&orgId=1&var-job=prometheustest&var-instance=10.16.206.216:9091&var-controllername=com.fang.bigdata.newsfbagentstatweb.controller.NewSfbAgentStatController&var-controllermethod=test&var-servicename=com.fang.bigdata.newsfbagentstatweb.service.NewSfbAgentStatServiceImpl&var-servicemethod=test&var-daoname=com.fang.bigdata.newsfbagentstatweb.dao.TestMapper&var-daomethod=test&var-jvm_memory_pool_heap=All&var-jvm_memory_pool_nonheap=All> 

### 6.给自己的微服务项目集成prometheus

* 完成第1和第4项内容

