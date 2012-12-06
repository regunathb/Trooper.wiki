The Trooper Batch Web Console is a web-based console available to primarily monitor job executions. It also provides ability to manually trigger deployed jobs. Note that this console is enabled only when the Trooper runtime is started in `server` mode in `bootstrap.xml` as shown below:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN" "http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<beans>
    <bean id="bootstrapInfo" class="org.trpr.platform.runtime.spi.bootstrap.BootstrapInfo">
        <property name="projectsRoot" value="$RUNTIME_CONFIG_PATH/../../../../" />
        <property name="applicationName" value="Test Runtime" />
        <property name="runtimeNature" value="server" />
        <property name="container" ref="containerImpl" />
        <property name="componentContainerClassName" value="org.trpr.platform.batch.impl.spring.SpringBatchComponentContainer" />
    </bean>
    <bean id="containerImpl" class="org.trpr.platform.runtime.impl.container.spring.SpringContainerImpl">
    </bean>
</beans>
```

The features available on this console as illustrated on this page:

* The home page of the web-console is available at `http://<server host>:8182` when the Trooper Batch profile runtime is started.
![Console Home Page](https://github.com/regunathb/Trooper/raw/master/docs/Batch%20web%20console%20home.png)