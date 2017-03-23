## Dependency Injection(Dependency Inversion)
The way in which we decouple the conventional dependency in objects such that they are not tied to each other.  

## Notes
*  Spring is a factory of beans.  
*  Spring container manages/handles life cycle of objects.   
*  Objects are created from Factory Pattern(Object Factory/Bean Factory).  
*  It reads from a configuration(spring.xml) and then returns back the object(spring bean) created.  
*  ApplicationContext is BeanFactory's big brother 👍  
  

  
```java
BeanFactory beanFactory = new XmlBeanFactory(new FileSystemResource("spring.xml"); 
/*ApplicationContext applicationContext = new ClasspathApplicationContext("spring.xml"); 
place the xml in classpath i.e. inside src.*/  
Triangle triangle = (Triangle)beanFactory.getBean("triangle");  
triangle.draw();  

draw(){  
System.out.println("Triangle drawn");  
}  
```
```xml
<beans>  
<bean id="triangle" class="com.industry.Triangle" />  
</bean>  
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
<beans>  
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
Singleton
Prototype
Request
Session
Global Session