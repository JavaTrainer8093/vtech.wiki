java 1.8 features
----------------
1.lambda expressions
2.functional interface
3.Default methods
4.predicate
5.functions
6.Double colon operator(::)
7.Stream api
8.date and time api.



advance java
jdbc
servlet
jsp

mini project by using jdbc,servlet,jsp (oracle 11g)

hibernate

spring - cover all the core concepts .

springboot

mini project by using spring,springboot

microservices and restfull concept.





--------------------------------------------
java 8 new features


after 1.5 version the next major version is 1.8.



1.lambda expressions
2.functional interface
3.Default methods
4.predicate
5.functions
6.Double colon operator(::)
7.Stream api
8.date and time api.



lambda expressions (->):
-----------------------

langues that using lambda expressions

c objective
c++
c
python
javascript
ruby  etc..

what is the lambda expression?
-------------------------------
lambda expression is just an anonymous functions(name less ).that means
the functions which  doesn't have the name , return type and acess modifiers.


it is also known as anonymous functions and function disclouser.



ex:1
-----

public void m1()
{
System.out.println("hello");

}

lambda expression
---------
	()-> { System.out.println("hello"); }

ex:2
----------

public void add(int a ,int b)
{
	System.out.println(a+b);
}
lambda expression
-----------------
 ( int a ,int b)-> sysout(a+b);

if the type of parameter can be decided by compiler we can remove directly

(a ,b)-> sysout(a+b);


ex-3:
-----
	public String str( String str)
	{
	return str;
	}
---------------
lambda expression.
----------------
	(String str)-> return str;
		or,
	(str)-> str;



conclusions:
------------
a lambda expressions can have zero or more number of parameters(arguments).

ex:
()->sop("hello")

2.usually we can specify type of parameter ,if compiler expects the type based on
context we can directly remove its type.


ex:
(int a, int b)->sop(a+b);
	
	(a,b)->sop(a+b);

3. if multiple parameters present these parameters shoulb be separate by comma(,)

4. if zero numbers of parameter available the we have to use empty parameter[like()].
	
	ex:	()->sop("hello");

5. if only one parameter is avilable and if compiler can expect the type then directly
  we can remove its type
  
  ex:
  	(int a) -> sop(a);
  		
  			(a)->sop(a);
  			
 6.once we write lambda expression  we can call that expression just like a
 method,for this we need functional interface.

		
		functional interface:
		--------------------
if an interface conatins only one abstract method ,such type of interface are 
called functional interface.

ex:
	Runnable  -> it contains only run() method.
	Comparable -> it contains only compareTo() method.
	Actionlistner -> it conatins  actionPerformed() method.
	Callable  -> it contains call() method.


in java 1.8 sun micro system introduced @functionalinterface annotation  to 
specify that interface is functional interface.

ex:
	@functional interface
	interface intef{
		public void m1();
	}

inside functional interface we can take only one abstract method,if we will take
more than one method we will get compile time error.

ex:
	@functional interface
	interface intef{
		public void m1();
		public void m2();		--> compiler error.
	}
	
inside funtional interface we have to take exactly only one abstract method ,if
we are not declaring  that abstract method then  we will get compiler error.
	
	ex:	@functional interface
		interface intef{
									--> compiler error.
		}
		

	functional interface with respect to inheritance:
	-------------------------------------------------
	
	if an interface extends functional interface  and child interface doesn't 
	contain any abstract method then the child interface is also known as
	functional interface.
	
	
	ex:
		@functional interface
		interface A {
			
			public void methodOne();
		}
		@functional interface
		interface B extends A{
		
		}
	
	in the child interface we can define exactly same parent interface
	abstract method.
	
	
	ex:
		@functional interface
		interface A {
			public void methodOne();
		}
		@functional interface
		interface B extends A {
		
			public void methodOne();
		}


















