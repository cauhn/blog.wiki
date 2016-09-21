#Mockito的使用#

在开发过程中总免不了合作开发，当双方的接口定义完成后，如何测试本方的接口以及行为。以下介绍 [Mockito][3]在测试中的使用

##1. Mockito的使用##
在pom中添加以下dependency
```
<dependency>
<groupId>org.mockito</groupId>
<artifactId>mockito-all</artifactId>
<version>1.9.0</version>
<scope>test</scope>
</dependency>
```
在代码中可以 `import org.mockito.Mockito`，然后调用其static方法


###1.1 模拟对象#
使用以下方法可以mock出对象，忽略其构造函数
```
T MockObj = Mockito.mock(T.class)
```

###1.2 模拟mock对象的行为#
创建一个ArrayList类的mock对象
```java
        ArrayList mockList = Mockito.mock(ArrayList.class);
```

###设定方法的返回值和异常#
```java
        Mockito.when(mockList.get(0)).thenReturn(1);
        Mockito.when(mockList.get(1)).thenReturn(2);
        Mockito.when(mockList.get(1)).thenThrow(new RuntimeException());
```
Mockito支持迭代方式的返回值的设定
```java
Mockito.when(mockList.get(0)).thenReturn(1).thenReturn(2);
```
Stub的另外一种风格，有同学说thenReturn方式，在实际调用函数时会执行原始函数，但是我在测试过程中并没有发现该情况
```java
        Mockito.doReturn(1).when(mockList).get(0);
        Mockito.doThrow(new RuntimeException()).when(mockList).clear();
```
迭代风格如下
```java
        Mockito.doReturn(1).doReturn(2).when(mockList).get(0);
```
无返回值的函数的mock方法只能使用do...的方式
```java
        Mockito.doNothing().when(mockList).clear();
```
支持对参数进行自定义扩展，比如说 我们想get()方法中都返回1
```java
        Mockito.when(mockList.get(Mockito.anyInt())).thenReturn(1);
        Assert.assertEquals(1, mockList.get(0));
        Assert.assertEquals(1, mockList.get(222));
```

###1.3 验证mock对象的方法#
Mock对象创建后便会自动记录自己的交互行为，因此，可以对其交互行为进行验证。最后，可以使用Assert验证返回值是否与预期的一致
```java
        Mockito.verify(mockList).get(1);
```

###1.4 spy的使用#
当我们只想mock实际对象的部分功能时，其余部分仍然执行原方法，这时我们可以建立一个spy对象
```java
        ArrayList list = new ArrayList();
        ArrayList mockList = Mockito.spy(list);
```

###1.5 Annotation的使用#
可以使用以下方法，可以注解的方式，快速的mock对象。注意，为了使注解生效，需要在@Before的方法内调用 `MockitoAnnotations.initMocks(testClass);`, 或者在testClass上加上`@RunWith(MockitoJUnitRunner.class)`注解
```java
    @Spy
    public ArrayList spyList = new ArrayList();

    @Mock
    public ArrayList mockList;

    @InjectMocks
    OutClass outClass = new OutClass();
```

##2. PowerMock的使用##
Mockito工具是无法对构造函数，静态函数，私有函数，Final函数以及系统函数的模拟，PowerMock在Mockito的基础上进行扩展，使用了定制的类加载器的技术，从而对上述缺陷的功能进行了补充，还是非常有效的。详情可以参见[PowerMock GitHub][1]

###2.1 模拟静态方法#
需要在testClass上添加 `@RunWith(PowerMockRunner.class)`
`@PrepareForTest(ClassThatContainsStaticMethod.class)`添加在test class上，注意需要使用`@PowerMockIgnore`忽略使用powermock classLoader加载它们。
使用`PowerMock.mockStatic(ClassThatContainsStaticMethod.class)`mock该类的所有方法

其他的构造函数，私有函数，final函数比较类似。

###2.2 与spring的结合使用#
经常碰到我们需要使用mock对象，又需要使用`SpringJUnit4ClassRunner`，PowerMock为我们提供了一种方便的方式。它能够识别出mockito的注解和spring的注解。
```java
@RunWith(PowerMockRunner.class)
@PowerMockRunnerDelegate(SpringJUnit4ClassRunner.class)
```

使用`@Configuration`注解类声明bean，这样，可以使用自己自定义行为的bean。
```java
@Bean
@Primary
public OutClass outClassBean() {
     return PowerMockito.mock(OutClass.class)
} 
```

如果需要mock的对象不是bean，则需要使用更高级的做法了。
###Mock Policies#
需要创建一个实现了PowerMockPolicy接口的类，例如，MyCustomMockPolicy.class。在test class中声明`@MockPolicy`注解即可。[源码][2]
```java
public interface PowerMockPolicy {

	/**
	 * Apply all class-loading related policies that must be present before the
	 * interception policies can take place.
	 * 
	 * @param settings
	 *            The settings objects where the class-loading policies can be
	 *            applied.
	 */
	void applyClassLoadingPolicy(MockPolicyClassLoadingSettings settings);

	/**
	 * Apply the interception policies, for example which methods that should be
	 * suppressed or which methods that should be intercepted and return some
	 * else than their original value.
	 * 
	 * @param settings
	 *            The settings objects where the interception policies can be
	 *            applied.
	 */
	void applyInterceptionPolicy(MockPolicyInterceptionSettings settings);
}
```
假设我们有个类如下所示：
```java
public class Dependency {

    private final DataObject dataObject;

    public Dependency(String data) {
        dataObject = new DataObject(data);
    }

    public DataObject getData() {
        return dataObject;
    }
}
```
如果我们想mock getData方法，可以如下做
```java
public class MyCustomMockPolicy implements PowerMockPolicy {

    /**
     * Add the {@link Dependency} to the list of classes that should be loaded
     * by the mock class-loader.
     */
    public void applyClassLoadingPolicy(MockPolicyClassLoadingSettings settings) {
        settings.addFullyQualifiedNamesOfClassesToLoadByMockClassloader(Dependency.class.getName());
    }

    /**
     * Every time the {@link Dependency#getData()} method is invoked we return a
     * custom instance of a {@link DataObject}.
     */
    public void applyInterceptionPolicy(MockPolicyInterceptionSettings settings) {
        final Method getDataMethod = Whitebox.getMethod(Dependency.class, "getData");
        final DataObject dataObject = new DataObject("Policy generated data object");
        settings.addSubtituteReturnValue(getDataMethod, dataObject);
    }
}
```

以上介绍了Mockito和PowerMockito的简单用法，基本可以实现简单的单元测试，功能测试。

***
[1]: https://github.com/jayway/powermock
[2]: https://github.com/jayway/powermock/wiki/MockPolicies
[3]: http://site.mockito.org/mockito/docs/current/org/mockito/Mockito.html