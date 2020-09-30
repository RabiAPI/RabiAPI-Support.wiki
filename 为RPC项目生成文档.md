# 为 RPC 项目生成文档

**RPC项目指的是所有直接使用`Java Interface`作为接口的项目，例如Apache Dubbo或者各类自研协议**

## 直接使用Javadoc作为文档

RabiAPI支持直接提取Javadoc中的内容作为文档展示，完全支持标准的Javadoc，**不需要学习任何特殊写法**。


###

> 代码示例

###

```java
/**
 * 这是服务的标题
 *
 * @author foo
 * @version 1.0.0
 */
public interface SimpleService {
    /**
     * 方法标题
     *
     * 方法内容方法内容方法内容方法内容
     * 方法内容方法内容方法内容方法内容
     * 方法内容方法内容方法内容方法内容
     * 方法内容方法内容方法内容方法内容
     *
     * @param aaa 第一个参数
     * @param bbb 第二个参数
     * @return 返回结果
     */
    public String queryFoo(String aaa, String bbb);
}
```

###

 - 接口Javadoc的第一行会作为服务的标题，显示在接口列表中
 - Javadoc中的标签会显示在每个API标题的下方
 - 方法Javadoc的第一行会作为该API的标题
 - 方法Javadoc后面的部分会作为`接口描述`单独展示
 - `@param`等标签会作为请求和响应的注释
 
## 使用自定义标签

在Javadoc中可以使用自定义的`@XXX`格式标签，你可以使用自定义标签标注API的其它信息，标注在`interface`上的标签会对所有方法生效。例如

 - 接口鉴权方式
 - 接口超时时间
 - 接口所使用的协议
 - 接口的调用次数限制
 
 ###
 
 > 代码示例
 
 ###
 
 ```java
 /**
 * 这是服务的标题
 *
 * @author foo
 * @version 1.0.0
 */
public interface SimpleService {
    /**
     * 自定义标签示例
     *
     * @接口协议 Apache Dubbo
     * @接口超时时间 3000毫秒
     * @调用频次限制 30次/每秒
     *
     * @return 返回结果
     */
    public String queryGoo();
}
 ```
 
###



