English | [简体中文](README.zh-CN.md)

# PlanaSpringTemplate

## Introduction ✈️

> PlanaSpringTemplate hand-writes Spring, Tomcat, Dubbo, MyBatis, and related technologies to
> understand how these popular frameworks work internally and to provide a lightweight alternative.
> The project integrates Spring's dependency injection (DI) and aspect-oriented programming (AOP),
> Tomcat's web server capabilities, and Dubbo's RPC service framework. It is intended for learning
> and research.

## Core modules 🚩

1. **Hand-written Spring framework**: basic dependency injection and aspect-oriented programming, simplifying Spring while keeping the core features.
2. **Hand-written Tomcat server**: handles HTTP requests and responses and can deploy simple web applications.
3. **Hand-written Dubbo service framework**: service registration, discovery, invocation, and RPC communication.
4. **Hand-written MyBatis framework**: writes and reads mapper XML files, loads configuration, connects to MySQL, and is JDBC-compatible.

## Examples 👻

### Spring example

```java
import org.springframework.stereotype.Component;

// Define a simple bean: UserService.java
public interface UserService {
    void sayHello();
}

// Implement the interface: Impl/UserServiceImpl.java
@Component
public class UserServiceImpl implements UserService{
    public void sayHello(){
        System.out.println("Plana Spring Template!");
    }
}

// Set the scan path: AppConfig.java
@ComponentScan("com.spring.service")
public class AppConfig {

}

// Test class: PlanaSpringExample.java
public class PlanaSpringExample {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppConfig.class);
        UserService userService = applicationContext.getBean("userService", UserService.class);
        userService.sayHello();
    }
}
```

```java
@Component("userService") // name the bean
@Scope("prototype")  // declare the scope; singleton is the default
public class UserServiceImpl implements UserService {

    @Autowired  // autowire
    private OrderService orderService;

    private String BeanName;

    @Override
    public void test() {
        System.out.println(orderService.order());
    }

}
```

### MyBatis example

> 1. Write the mybatis-config file.

```xml
<configuration>
    <!-- dataSource is the database connection source -->
    <dataSource>
        <property name="driveClass" value="com.mysql.cj.jdbc.Driver"/>
        <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/richu1?useSSL=false&amp;serverTimezone=UTC"/>
        <property name="username" value="root"/>
        <property name="password" value="password"/>
    </dataSource>

    <!-- mapper points to the Mapper XML file -->
    <mapper resource="mapper/UserMapper.xml"/>
</configuration>
```

> 2. Write the mapper file.
> Below is an example Java interface for `UserMapper`.

```java
public interface UserMapper {
    List<User> list();

    User findUserById(Long id);

    Integer addUser(User user);

    Integer updateUser(User user);

    Integer deleteUser(Long id);
}
```

> Below is an example `UserMapper` XML file.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<mapper namespace="com.richuff.mapper.UserMapper">
    <select id="list" resultType="com.richuff.entity.User">
        select * from user
    </select>

    <select id="findUserById" parameterType="java.lang.Long" resultType="com.richuff.entity.User">
        select * from user where id = #{id}
    </select>

    <insert id="addUser" parameterType="com.richuff.entity.User">
        insert into user(id,name,age) values(#{id},#{name},#{age})
    </insert>

    <update id="updateUser" parameterType="com.richuff.entity.User">
        update user set name=#{name},age=#{age} where id = #{id}
    </update>

    <delete id="deleteUser"  parameterType="java.lang.Long">
        delete from user where id=#{id}
    </delete>
</mapper>
```

> 3. Initialize MyBatis in Java and call the mapper.

```java
public class MybatisTest {
    UserMapper userMapper;

    @Before
    public void init()  {
        String resourceName = "mybatis-config.xml";
        InputStream resource = Resource.getResourceAsStream(resourceName);
        SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(resource);
        SqlSessionDefault sqlSession = (SqlSessionDefault) sqlSessionFactory.openSession();
        userMapper = (UserMapper) sqlSession.getMapper(UserMapper.class);
    }

    @Test
    public void testGet(){
        Long id = 3L;
        User user = userMapper.findUserById(id);
        System.out.println("user = " + user);
    }

    @Test
    public void testDelete(){
        Long id = 3L;
        Integer count = userMapper.deleteUser(id);
        System.out.println("count = " + count);
    }

    @Test
    public void testUpdate(){
        Integer integer = Integer.valueOf("100");
        User user = User.builder().id(666L).name("cnm").age(integer).build();
        Integer count = userMapper.updateUser(user);
        System.out.println("count = " + count);
    }

    @Test
    public void testInsert(){
        Integer integer = Integer.valueOf("100");
        User user = User.builder().id(3L).name("cnm").age(integer).build();
        Integer count = userMapper.addUser(user);
        System.out.println("count = " + count);
    }
}
```

## Contributing 🤝

Contributions of all kinds are welcome: typo fixes, issues, documentation improvements, and new
features all help.

✅ Before you start

1. Read the code of conduct, if applicable.
2. Familiarize yourself with the README and directory structure.
3. Search existing issues before reporting a bug or proposing a feature.

🐛 Reporting issues

Please use the issue template and include:

1. A clear title
2. Reproduction steps
3. Expected behavior vs. actual behavior
4. Environment details (OS, browser, version, etc.)

🔧 Pull requests

1. Fork the repository.
2. Clone it locally:
   ```bash
   git clone https://github.com/your-name/your-project.git
   cd your-project
   ```
3. Create a branch:
   ```bash
   git checkout -b fix/your-fix
   git checkout -b feature/your-feature
   ```
4. Commit your changes. Conventional Commits are recommended:
   ```bash
   fix: correct the mobile navigation layout
   feat: add user avatar upload
   docs: update the Node version requirement in the install guide
   ```
5. Push to your fork:
   ```bash
   git push origin fix/your-fix
   ```
6. Open a pull request with a concise title and a linked issue if applicable, e.g. `Closes #123`.

🙋‍♂️ Questions?

Open a discussion or ask in an issue; we will reply as soon as possible.

## License 🚀

This project is released under the [MIT License](LICENSE). You are free to use, modify, and
redistribute the code.

## Thanks ❤️

<a href="https://github.com/AroPula/PlanaSpringTemplate/graphs/contributors" target="_blank">
  <img src="https://contrib.rocks/image?repo=AroPula/PlanaSpringTemplate" />
</a>
