
从本文开始，我们将一步步讨论思奇看板中的技术实践。本文讨论的是自动化测试方面的应用，技术上采用spring-test、rest-assured和HSQL.

***需求描述***
我们有一个创建entry的Web API,接口信息如下：

```json
url:/entries

request:
{
    "title": "this is the entry title."
}

response:
{
    "title": "this is the entry title.",
    "reporter": 11222,
    "_links": {
        "all": {
            "href": "http://localhost:8007/entries"
        },
        "self": {
            "href": "http://localhost:8007/entries/fooId"
        },
        "del": {
            "href": "http://localhost:8007/entries/fooId"
        },
        "tasks": {
            "href": "http://localhost:8007/entries/fooId/tasks"
        }
    }
}

```
现在我们要对这个接口实现自动化测试，需要考虑的有如何启动服务、如何发送请求以及如何准备、维护数据，针对这几点，我们分别从以下五个方面来实现测试：

### 一、配置内存数据库

我们知道，一个有效的单元测试必须能够在没有网络连接的情况下随时随地运行，这就要求我们不能连接指定的、架设于程序之外的数据库服务器，所以内存数据库就成了必然的选择。

内存数据库非常小巧，可以在单元测试运行时启动，并在测试运行结束后关闭，中途还可以根据业务需要来操作数据库。在思奇看板中，我们选择的是HSQL，spring-boot对它的支持很友好，关于它的配置也十分简单。

如果你已经下载了思奇看板的源码，那你肯定会发现在ORM方面我们使用的是Mybatis.所以，在测试中，我们也必须使用mybatis，我们不能无视它的存在而通过另外的途径去操作数据库，要知道在集成测试中，对mybatis中mapper文件的测试也是测试的一部分。幸运的是，HSQL对Mybatis已经有了足够好的支持，来看下业务代码中我们是如何配置mapper文件的：

```java
  @Bean
  public SqlSessionFactory sqlSessionFactory() throws Exception {
        SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
        sqlSessionFactoryBean.setDataSource(dataSource());

        PathMatchingResourcePatternResolver resolver = new PathMatchingResourcePatternResolver();
        org.apache.ibatis.session.Configuration configuration = new org.apache.ibatis.session.Configuration();
        Interceptor[] interceptors = {dbInterceptor};
        sqlSessionFactoryBean.setPlugins(interceptors);
        sqlSessionFactoryBean.setMapperLocations(resolver.getResources("classpath:org/thiki/kanban/mybatis/**/*.xml"));
        return sqlSessionFactoryBean.getObject();
    }
```
这段配置还能够看懂吧？没错，我们不需要动它，就这样就够了。那我们要修改的是什么？是`DatabaseConfig.java`中的`dataSource()`,它配置的是`mysql`，如下：

```java
   @Bean
   public DataSource dataSource() {
        DriverManagerDataSource mysql = new DriverManagerDataSource();
        mysql.setDriverClassName(driver);
        mysql.setUrl(url);
        mysql.setUsername(userName);
        mysql.setPassword(password);
        return mysql;
    }
```
所以，我们要想在测试中使用内存数据库，就必须重写`dataSource`，就是下面这样：

```java
@Configuration
public class TestContextConfiguration {
    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.HSQL)
                .addScript("classpath:hsql_init.sql")
                .build();
    }
}

```

关于HSQL的dataSource的配置没有其他好说的了，当然除了这段配置外，别忘了准备hsql_init.sql，我们需要它来初始化数据库。

### 二、配置Spring及Runnner

在上面的第一步，我们已经配置好了内存数据库，而如果我们想让spring项目在运行时使用它，还需要配置SpringApplicationConfiguration.

给测试类添加注解

```java
@SpringApplicationConfiguration({Application.class, TestContextConfiguration.class})
```
其中`Application`是业务代码的程序入口，`TestContextConfiguration`是我们在上一步创建的配置类。

OK，`SpringApplicationConfiguration`的配置就是这样，如此简单。当然，要想从测试启动程序，还没有结束，还需要在测试类上再加两个注解：

```java
@WebIntegrationTest("server.port:8007")
@RunWith(SpringJUnit4ClassRunner.class)
```
第一个注解就是用来指定服务端口号的。

### 三、配置Rest-assured

通过前面两步，我们已经完成了内存数据库和spring的配置，没错，服务方面的配置已经结束，现在服务已经可以启动了。所以接下来，就需要配置Rest-assured了。Rest-assured是一个用来专门用来测试Restful APIs的工具，要想更多了解，可以移步到它的官网。

在思奇看板中，Rest-assured需要的设置并不多，目前只需要指定它的端口号即可：

```java
RestAssured.port = port;
```

配置好端口号之后，那么Rest-assured在每次发送请求时就不再需要写完整的路径，比如原先路径是`http://localhost:8080/entries`，那么配置端口号之后，直接写`/entries`即可，是不是简捷了很多？

### 四、配置JdbcTemplate

在前面已经说了，我们可以在测试的过程中可以直接操作数据库，而能完成这件事情的就是JdbcTemplate.
那如何才能通过JdbcTemplate随心所欲地操作内存数据库？答案就在下面：

```java
 @Autowired
 protected DataSource db;
 
 @Before
 public void setUp() {
     jdbcTemplate = new JdbcTemplate(db);
 }   
```

我们在@Before中把jdbcTemplate对象准备好后，在各个测试用例中就可以直接使用了。jdbcTemplate提供了诸如execute、query、queryForList等非常多的方法，使用起来竟也如此方便，举个通过SQL清理数据库的栗子：

```java
jdbcTemplate.execute("TRUNCATE TABLE kb_entry");

```

### 五、编写测试          

现在，我们走完了四步，万事已经具备，可以着手写测试了！还记得我们在开头的提的需求吗？不清楚地话再回去看看。根据业务需求，我们编写单元测试如下：

```java
@RunWith(SpringJUnit4ClassRunner.class)
public class EntriesControllerTest extends TestBase {

@Test
public void shouldReturn201WhenCreateEntrySuccessfully() {
        given().header("userId", "11222")
                .body("{\"title\":\"this is the entry title.\"}")
                .contentType(ContentType.JSON)
                .when()
                .post("/entries")
                .then()
                .statusCode(201)
                .body("title", equalTo("this is the entry title."))
                .body("reporter", equalTo(11222))
                .body("_links.all.href", equalTo("http://localhost:8007/entries"))
                .body("_links.tasks.href", equalTo("http://localhost:8007/entries/fooId/tasks"))
                .body("_links.self.href", equalTo("http://localhost:8007/entries/fooId"))
                .body("_links.del.href", equalTo("http://localhost:8007/entries/fooId"));
    }
｝
```

前面几个步骤地配置，我们把它提取到了基类中：

```java
@SpringApplicationConfiguration({Application.class, TestContextConfiguration.class})
@WebIntegrationTest("server.port:8007")
public class TestBase {
    protected static int port = 8007;

    @Autowired
    protected DataSource db;
    protected JdbcTemplate jdbcTemplate;

    @Before
    public void setUp() {
        jdbcTemplate = new JdbcTemplate(db);
    }

    @BeforeClass
    public static void globalInit() {
        RestAssured.port = port;
    }
}

```



