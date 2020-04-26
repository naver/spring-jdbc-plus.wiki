# Spring Boot Starter Data JDBC Plus SQL

* Gradle
```gradle
buildscript {
    repositories {
        mavenCentral()
        mavenLocal()
        maven {
            url "https://repo.spring.io/milestone/"
        }
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:2.2.6.RELEASE")
    }
}

dependencies {
    implementation("com.navercorp.spring:spring-boot-starter-data-jdbc-plus-sql:2.0.0.RC1")
    implementation("org.springframework.data:spring-data-jdbc:2.0.0.RC1")
    implementation("org.springframework.data:spring-data-relational:2.0.0.RC1")
    implementation("org.springframework.data:spring-data-commons:2.3.0.RC1")
}
```

* Maven
```xml
<repositories>
    <repository>
        <id>repository.spring.milestone</id>
        <name>Spring Milestone Repository</name>
        <url>http://repo.spring.io/milestone</url>
    </repository>
</repositories>

<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>com.navercorp.spring:spring-boot-starter-data-jdbc-plus-sql</artifactId>
	<version>2.0.0.RC-PRE1</version>
</dependency>
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-jdbc</artifactId>
	<version>2.0.0.RC1</version>
</dependency>
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-relational</artifactId>
	<version>2.0.0.RC1</version>
</dependency>
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-commons</artifactId>
	<version>2.3.0.RC1</version>
</dependency>
```

* Java Codes
```java
@Table("n_order")
@Data
public class Order {
    @Id
    @Column("order_no")
    private Long orderNo;

    @Column("price")
    private long price;

    @Column("purchaser_no")
    private String purchaserNo;
}

public interface OrderRepository extends CrudRepository<Order, Long>, OrderRepositoryCustom {
}

public interface OrderRepositoryCustom {
    List<Order> findByPurchaserNo(String purchaserNo);
}

public class OrderRepositoryImpl extends JdbcRepositorySupport<Order> implements OrderRepositoryCustom {
	private final OrderSql sqls;

	public OrderRepositoryImpl(EntityJdbcProvider entityJdbcProvider) {
		super(Order.class, entityJdbcProvider);
		this.sql = sqls(OrderSql::new);
	}

	@Override
	public List<Order> findByPurchaserNo(String purchaserNo) {
		String sql = this.sql.selectByPurchaserNo();
		return find(sql, mapParameterSource()
			.addValue("purchaserNo", purchaserNo));
	}
}
```

* Groovy codes for SQL
```gradle
implementation("org.codehaus.groovy:groovy:${groovyVersion}")
```
```groovy
class OrderSql extends SqlGeneratorSupport {

    String selectByPurchaserNo() {
        """
        SELECT ${sql.columns(Order)}
        FROM n_order
        WHERE purchaser_no = :purchaserNo
        """
    }
}
```

## JdbcRepositorySupport, JdbcDaoSupport
- [Customizing Individual Repositories](https://docs.spring.io/spring-data/jdbc/docs/1.1.6.RELEASE/reference/html/#repositories.single-repository-behavior) 로 SQL 실행 코드를 직접 작성할 때 필요한 코드 및 지원 메소드를 제공한다.

```java
```