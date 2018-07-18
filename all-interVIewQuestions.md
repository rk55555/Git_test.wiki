page
pagecotext
request
reponse
application
out
exception
config
session

spring

what is IOC
Whaat is use of IOC
What is DI
How we are achiving DI In Spring
Sping Bean Scope
Annotaion Based/Xml Based Configuration
Bean LIfe Cylce,Bean Properties
Setter,Getter/Construction Based DI ,When We use,where we use,
LIttile bit of Spring MVC
Basics of Spring AOP


Sping Bean Scope(request,prototype,session,singleton,Global Session)

spring bean lifecycle:
1)The container look at the beans.xml for bean defination
2)using reflection creates bean of object and if any properties defined in beans definations and its will assign to it.
3)if bean implements beanNAmeAware interface the factory calls setBeanName and assign bean's id.
4)if bean implements beanFactoryAware interface the factory calls setBeanFactory()  and assign instance of itself.
5)if there are any beanpostproccessers are available/associate  with bean,thier post-proccessbeforeInitilaiztion () method called before properties are set to bean.
6)if an init() method thier called.
7)if bean implements disposablebean interface ,its called destroy () method the bean no longer user for the appliaction
8)if the bean defination in the configuration file it contains destory-method attribute.then the corresponding method defination in bean class will be called.


DI (Injection Types setter,Constructor(DataSource)) && IOC( Container Class are BeanFactory ,ApplicationContext)
Bean LIfe Cylce
spring mvc Flow

Servlets:
 Forward,
 JSp
 Directives
JspImplicity Objects

Collections:
HT vs HM(convert HM to Synchronized Without Collections Class Methods?) && concurrent HashMap
convert List to Set,ArrayList Vs LinkedList

java 5
	Generics
	For/in loop
	Autoboxing/Unboxing
	Typesafe Enums
	Varargs
	Static Import
	Annotations (Metadata)
	
	
	genirics:
	used for typeSafe Datastructures.if we are using Genrics we can store .retrive a specfic Data Then we dont need to TypeCast manually to Specfic Object .
	if you want to Try to store other Object its  giving Exception 
	
	For/in Loop(forEach):
	
	you want to retrive data from class or object For unlimted time then use for Each its better comapre to Iterartor,iterator its take huge time Comare to forEach .
	 Autoboxing/Unboxing:
	 converting Wrapper Class to Primitive Types is Called Autoboxing.reverse is called unboxing


Exceptions:
class.forName() Explaining
classNotFoundException vs noclassDeffinationError
Strings 




JSp:
Tags

Scriplets :used For run java code
				<% statement %> 
				
Expression Tag: print values with out using println
<%= statment%>	

Declartion Tag:		used for decalring varaibles and methods 

jsp Implicity Objects:
request
response
session
application
page
pageContext
config
out
exception


Request     httpservletRequest   --- it creates for every jsp for getting details like parameters ,server details..etc
Response    httpServletResponse   --it creates for every jsp for  sending appropriate data or redirect to another Resource
session     httpsession
appliction  servletContext        ---same like config but it creates only one object for project 
config      servletConfig     --- it creates for every jsp page .mainly used for get initalizationParameters  from container (web.xml)
page        Object
pageContext pageContext
out         jspWritter
exception   Throwble



Directives:
		used for  pass messages to web container to translate  jsp page to  corresponding servletConfig
		
		Three Directives are avialble
		1)pageDirective
		2)include directive
		3)TagLib directive
		
		syntax:
			<%@ directive attribute="value" %>  
		
PageDirective:
attributes used for total jsp Page.
the attributes are:
import,contentType,extends,info,buffer,language,isElIgnore,isThreadSafe,isErrorPage,errorPage,sessio,autoFlesh,pageEncoding
import,content,session,autoflseh,iselignore,iserrorr,error,info,buffer,isThreadsafe,extends,language,pageEncodeing


MY interview Questions

1)synchronize
2)hashmap and hashset

3)what is maven explain in details 

4) what is spring mvc2  can you differniate with spring mvc3

5) in the production environment you have and  isuue how to resolve it.just tell the flow

6)you have any idea about deployment tools ?

7)explain login and home scenario how do you develop the project.exact steps

8)differniate between mongodb and oracle.

9)what is gridfs?  

10)what is amazon websevice.which purpose  you used in your project.

11) what is mvc and tell me the use? 

12)applciation server vs web server.

13)what is singleton desin pattern where do  used in  your project,write a sample singleTon design pattern.

14)Tell the flow of spring mvc.
15)tell your strength and weakness
16) what is default scope in jsp
17)what is implicity objects in jsp
18)servlet life cycle

// ..delite ..
1)arraylist  vs linkedlist
2)string vs stringbuffer
	string 1="a",
	stringBuffer 2="a";
	 how to add extra data like 'aa'
	 1 =1 + 'aa';
	 2.append("aa");
	  
3) can we  avoid override a method with out using private,abstract?