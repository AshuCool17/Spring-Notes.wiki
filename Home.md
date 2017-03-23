## Dependency Injection(Dependency Inversion)
The way in which we decouple the conventional dependency in objects such that they are not tied to each other.  

## Notes
*  Spring is a factory of beans.  
*  Spring container manages/handles life cycle of objects.   
*  Objects are created from Factory Pattern(Object Factory/Bean Factory).  
*  It reads from a configuration(spring.xml) and then returns back the object(spring bean) created.  

## ApplicationContext 
*  It is BeanFactory's big brother 👍. 
*  It offers more functionality than BeanFactory, and hence prevailed over the later.
*  It returns the spring bean only when a request is made using getBean("triangle"). Prior to that, AP looks up the spring.xml file, creates the bean and the desired bean is made available even before even a request is made.  
 
```java
BeanFactory beanFactory = new XmlBeanFactory(new FileSystemResource("spring.xml"); 
/*ApplicationContext applicationContext = new ClasspathApplicationContext("spring.xml"); 
place the xml in classpath i.e. inside src.*/  
Triangle triangle = (Triangle)beanFactory.getBean("triangle");  
triangle.draw();  

//somewhere in the code in Triangle class
draw(){  
System.out.println("Triangle drawn");  
}  
```
```xml
<beans>  
<bean id="triangle" class="com.industry.Triangle" />  
</beans>  
```

## Adding a preset value to the object  
```java

private String type;

//code for getter and setter for type;

draw(){  
System.out.println(getType+" Triangle drawn");  
}  
```
```xml
<beans>  
<bean id="triangle" class="com.industry.Triangle" />  
 <property name = "type" value = "Equilateral" /> 
</bean>  
```

Using constructor  
```
public Triangle(String type){  
      this.type = type;  
}  
```
```xml 
<bean id="triangle" class="com.industry.Triangle" />  
 <constructor-arg value = "Equilateral" /> 
</bean>  
```

## Inner Beans
*  To be used when the bean is not being used anywhere else in the code(single time use/ inline bean definition).  
*  We will write the bean definition inline with outer bean.  
*  Need not to specify bean id as it wont be used anywhere else.  
*  Alternate to ref attribute.  

## Alias
*  Providing alternate name for the bean.  

```xml
<alias name = "triangle" alias = "otherTriangle" />
```
otherTriangle is the alias name and hence can be used in place of bean name viz. triangle.

## idref
*  Ensuring there exists a bean by the id mentioned under idref tag.  
*  If not found compiler throws an exception.  

```xml
<property name = "PointA">
 <idref = "zeroPoint" />  
</property>
```

## Autowiring
Can be achieved through  
1. byName (bean name same as member field name, no need to specify property names)
2. byType (achieved only if different types of field are present)
3. constructor (achieved through constructor)
4. default (not autowired)

## Scopes in Spring
Singleton - Only 1 bean created by bean factory throughout.  
Prototype - Can instantiate any number of bean as and when required.  
Request - Instantiates bean per servlet request.  
Session - Instantiates bean per session.  
Global Session - Instantiates bean per HTTP session. 

## Bean Definition Inheritance
Inherits the property of bean definition of other bean through the attribute parent="parentBeanId".  

```xml
/* <bean id="parenttriangle" class="com.industry.Triangle" abstract="true"/>
abstract="true" is to be used when we want to use parenttriangle as a template and not to be initialized as a bean */

<bean id="parenttriangle" class="com.industry.Triangle" />
<property name="points" >
<list>
<ref bean="pointA" />
</list>
</property>
</bean>

<bean id="triangle1" class="com.industry.Triangle" parent="parenttriangle"/>  
<property name="points" >
<list merge="true">
<ref bean="pointB" />
</list>
</property>
</bean>
```
## Lifecycle Callbacks
There are callbacks that can be called when the bean is being created and when the bean is about to be destroyed.  

```java
AbstractApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
context.registerShutdownHook();
```
closes the applicationContext and destroy all the beans.
implementing InitializingBean and DisposableBean i/f and adding unimplemented methods respectively.
```xml
<bean id=triangle" class="com.industry.Triangle" autowire="byName" init-method="myInit" destroy-method="cleanup"/>
```
```java
public void myInit(){
      System.out.println("Init method called");
}

public void cleanup(){
      System.out.println("Destroy method called");
}
```

applying init and detroying methods globally  
```xml
<beans default-init-method="myInit" default-destroy-method="cleanup">
       <bean id=triangle" class="com.industry.Triangle" autowire="byName"/>
</beans>
```

## PropertyPlaceHolder as a BeanFactoryPostProcessor

```xml
<bean id="PointA" class="com.industry.Point" >
 <property name="x" value="${pointA.pointX}" />
 <property name="y" value="${pointA.pointY}" />
</bean>

<bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
 <property name="locations" value="pointsConfig.properties" />
</bean>
```

pointsConfig.properties
```properties
${pointA.pointX}=0
${pointA.pointY}=0
```
* executed before bean factory gets executed.
* beanfactory will not see this place holders, it will directly see these as substituted values.  

## Some Annotations
@Required - use to throw an exception at the bean creation phase when a property goes missing in the bean.  
@Autowired - manages dependency injection  
First looks for the type of bean in spring.xml for a match.  
Secondly looks for the name of bean in spring.xml for a match.  
Lastly looks for the tag qualifier in spring.xml for a match.  

## J250 standard annotations
@Resource - Checks for the name with the bean definition in the xml.  
@PostConstruct - Ensures code to be run as soon as bean in initialized.  
@PreDestroy - Ensures code to be run just before destroying the bean.To be used along with registerShutdownHook().  

<context:annotation-config /> is the shortcut for writing all the bean definitions for the respective beanPostProcessor.