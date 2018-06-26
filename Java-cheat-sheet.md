## JVM parameters
### garbage collection
~~~bash
-XX:+UseG1GC -XX:G1RSetUpdatingPauseTimePercent=5 -XX:MaxGCPauseMillis=800 -XX:InitiatingHeapOccupancyPercent=70 -XX:ParallelGCThreads=8 -XX:ConcGCThreads=8
~~~

## Hibernate
### PowerMock + Hibernate
~~~java
  @RunWith(PowerMockRunner.class)
  // Avoids something like that:
  //   java.lang.LinkageError: loader constraint violation: loader (instance of org/powermock/core/classloader/MockClassLoader) previously initiated loading for a different type with name "javax/management/MBeanServer"
  @PowerMockIgnore({
    /* hibernate fuckups */ "javax.management.*",
    /* other fuckups */ "org.apache.http.conn.ssl.*", "com.amazonaws.*", "javax.net.ssl.*","com.sun.*"})
  @PrepareForTest({MyClass.class})
  public class MyServiceTest {
      @Test
      public void test() throws Exception {
         assert true;
      }
  }
~~~

### Hibernate SQL logging
Put the following lines in your ```log4j.properties```.
~~~
log4j.logger.org.hibernate.SQL=DEBUG
log4j.logger.org.hibernate.type=TRACE
~~~