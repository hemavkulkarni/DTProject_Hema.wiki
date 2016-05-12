Model Class->Movies
Service Interface->MoviesService
Service Class->MovieServiceImpl
Repository Interface->MoviesDao
Repository Class->MoviesDaoImpl
Controller->MovieController
xml files: Web.xml, dispatcher-servlet.xml, pom.xml
Webpages:-index.jsp, login.jsp, register.isp, aboutus.jsp, contactus, displayProducts.jsp, addProducts.jsp
Web.xml
<web-app xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"  
 xsi:schemaLocation="http://java.sun.com/xml/ns/javaee   
       http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd"  
 version="2.5"> 
 
  <servlet>
		<servlet-name>dispatcher</servlet-name>
		<servlet-class>
			org.springframework.web.servlet.DispatcherServlet
		</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>

	<servlet-mapping>
		<servlet-name>dispatcher</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>
 
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/dispatcher-servlet.xml</param-value>
	</context-param>
 
	<listener>
		<listener-class>
			org.springframework.web.context.ContextLoaderListener
		</listener-class>
	</listener>  
	<welcome-file-list>
	<welcome-file>index.jsp</welcome-file>
	</welcome-file-list>
</web-app>
Dispatcher-servlet.xml
<beans 
xmlns="http://www.springframework.org/schema/beans"
xmlns:context="http://www.springframework.org/schema/context"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:tx="http://www.springframework.org/schema/tx"
xsi:schemaLocation="http://www.springframework.org/schema/beans
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
  http://www.springframework.org/schema/mvc
  http://www.springframework.org/schema/mvc/spring-mvc-3.0.xsd
  http://www.springframework.org/schema/context
  http://www.springframework.org/schema/context/spring-context-3.0.xsd
  http://www.springframework.org/schema/tx 
  http://www.springframework.org/schema/tx/spring-tx.xsd">
 
<context:component-scan base-package="com" />
<mvc:resources mapping="/resources/**" location="/resources/" />

 <bean
class="org.springframework.web.servlet.view.InternalResourceViewResolver">
<property name="prefix">
<value>/WEB-INF/views/</value>
</property>
<property name="suffix">
<value>.jsp</value>
</property>
</bean>
<mvc:resources mapping="/resources/**" location="/resources/" />
<mvc:annotation-driven/>
<bean id="myDataSource"
        class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="org.h2.Driver" />
        <property name="url" value="jdbc:h2:tcp://localhost/~/test" />
        <property name="username" value="sa" />
        <property name="password" value="" />
    </bean>
    
    
    <bean id="sessionFactory"
        class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">

        <property name="dataSource" ref="myDataSource" />
        <property name="packagesToScan" value="com.Model" />

        <property name="hibernateProperties">
            <props>
                <prop key="hibernate.dialect">org.hibernate.dialect.H2Dialect</prop>
                <prop key="hibernate.hbm2ddl.auto">create</prop>
                <prop key="hibernate.show_sql">true</prop>
            </props>
        </property>
    </bean>
 <mvc:annotation-driven/>
    <bean id="transactionManager"
        class="org.springframework.orm.hibernate4.HibernateTransactionManager">
        <property name="sessionFactory" ref="sessionFactory" />
    </bean>
</beans>
HomeController
package com.controller;
import org.springframework.stereotype.Controller;
import org.springframework.validation.BindingResult;

import java.util.HashMap;
import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;
import com.Model.*;
@Controller
public class MovieController 
{
	@Autowired
	private MovieService mService;
	@RequestMapping("/AddMovie")
	public String addmovie()
	{
		return "AddMovie";	 
	}
	@RequestMapping("/ViewMovies")
	public String viewMovies()
	{
		return "ViewMovies";
	}  
	@RequestMapping("/")  
    public ModelAndView saveUserData(@ModelAttribute("Movies") Movies m1, BindingResult result)
	{  
		mService.addMovie(m1);
		System.out.println("Save User Data");  
        return new ModelAndView("index");    
    }	
		@RequestMapping("/index")
		public String Index()
		{
			return "index";
		}
		@RequestMapping("/contact")
		public String Contact()
		{
			return "contact";
		}
		@RequestMapping("/reg")
		public String Reg()
		{
			return "reg";
		}
		@RequestMapping("/login")
		public String Login()
		{
			return "login";
		}
		@RequestMapping("/movies")
		public String Movies()
		{
			return "movies";
		}	
}
Movies.java
package com.Model;
import java.io.Serializable;


import javax.persistence.*;
@Entity
@Table(name="Movies")
public class Movies 
{
	@Id
	@GeneratedValue
	private int movieid;

	@Column(name="Moviename")
	private String movienm;
	@Column(name="MovieCategory")
	private String moviecat;		
	@Column(name="TicketPrice")	
	private int price;
	@Column(name="Quantity")
	private int qty;
	
	
	public int getMovieid() {
		return movieid;
	}
	public void setMovieid(int movieid) {
		this.movieid = movieid;
	}
	public String getMoviecat() {
		return moviecat;
	}
	public void setMoviecat(String moviecat) {
		this.moviecat = moviecat;
	}
	public String getMovienm() {
		return movienm;
	}
	public void setMovienm(String movienm) {
		this.movienm = movienm;
	}
	public int getPrice() {
		return price;
	}
	public void setPrice(int price) {
		this.price = price;
	}
	public int getQty() {
		return qty;
	}
	public void setQty(int qty) {
		this.qty = qty;
	}
}
MoviesDAO.java
package com.Model;
public interface MoviesDAO
{
	public void addMovie(Movies m1);
	public void deleteMovie(Movies m1);
}
MoviesDAOImpl
package com.Model;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.springframework.beans.factory.annotation.Autowired;  
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;
@Repository("MovieDAO")
public class MovieDAOImpl implements MoviesDAO 
{
	@Autowired
	public SessionFactory sessionfactory;
	@Transactional
	public void addMovie(Movies m1)
	{
		System.out.println("inside add movie");
		Session sess=sessionfactory.openSession();
		
		Transaction trans=sess.beginTransaction();
		sess.save(m1);
		System.out.println("Inserted Successfully");
		trans.commit();
		sess.close();
		//sessionfactory.getCurrentSession().saveOrUpdate(m1);			
	}
	@Transactional
	public void deleteMovie(Movies m1)
	{
		/*Session sess=sessionfactory.getCurrentSession();
		 */
		sessionfactory.getCurrentSession().createQuery("DELETE FROM MOVIES WHERE movieid="+m1.getMovieid()).executeUpdate();	 
	}
}
MovieService.java
package com.Model;

import org.springframework.beans.factory.annotation.Autowired;
import java.util.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.annotation.Propagation;
@Service("MovieService")
public class MovieServiceImpl implements MovieService 
{	
	@Autowired
	private MoviesDAO moviesdao;
	//@Transactional(propagation=Propagation.REQUIRED,readonly=false)
	@Transactional
	public void addMovie(Movies m1)
	{
		moviesdao.addMovie(m1);		
	}
	@Transactional("deleteMovie")
	public void deleteMovie(Movies m1)
	{
		moviesdao.deleteMovie(m1);
	}
	@Override
	public Object listEmployeess() 
	{
		return null;
	}
}
MovieServiceImpl.java
package com.Model;

import org.springframework.beans.factory.annotation.Autowired;
import java.util.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.annotation.Propagation;
@Service("MovieService")
public class MovieServiceImpl implements MovieService 
{	
	@Autowired
	private MoviesDAO moviesdao;
	//@Transactional(propagation=Propagation.REQUIRED,readonly=false)
	@Transactional
	public void addMovie(Movies m1)
	{
		moviesdao.addMovie(m1);		
	}
	@Transactional("deleteMovie")
	public void deleteMovie(Movies m1)
	{
		moviesdao.deleteMovie(m1);
	}
	@Override
	public Object listEmployeess() 
	{
		return null;
	}
}
Index.jsp
<html>
<body>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
  <%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>   
  <style>
    /* Remove the navbar's default rounded borders and increase the bottom margin */ 
    .navbar {
      margin-bottom: 50px;
      border-radius: 0;
    }
    
    /* Remove the jumbotron's default bottom margin */ 
     .jumbotron {
      margin-bottom: 0;
    }
   
    /* Add a gray background color and some padding to the footer */
    footer {
	  background-color: #f2f2f2;
      padding: 25px;
    }
  </style>
</head>
<body>

<div class="jumbotron">
  <div class="container text-center">
    <h1>Online Book Movie</h1>      
    <p>Mission, Vision & Values</p>
  </div>
</div>
<nav class="navbar navbar-inverse">
  <div class="container-fluid">
    <div class="navbar-header">
      <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>
        <span class="icon-bar"></span>                        
      </button>
      <a class="navbar-brand" href="#">Logo</a>
    </div>
    <div class="collapse navbar-collapse" id="myNavbar">
      <ul class="nav navbar-nav">
        <li class="active"><a href="#">Home</a></li>
        <li><a href="="<c:url value='/movies'/>">Movies</a></li>
        <li><a href="="<c:url value='/AddMovie'/>">Admin</a></li>      
        <li><a href="<c:url value='/contact'/>">ContactUs</a></li>
      </ul>
      <ul class="nav navbar-nav navbar-right">
        <li><a href=""<c:url value='/login'/>"><span class="glyphicon glyphicon-user"></span> Login</a></li>
        <li><a href="<c:url value='/reg'/>"><span class="glyphicon glyphicon-shopping-cart"></span>Register</a></li>
      </ul>
    </div>
  </div>
</nav>

<div class="container">    
  <div class="row">
    <div class="col-sm-4">
      <div class="panel panel-primary">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/3.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
    <div class="col-sm-4"> 
      <div class="panel panel-danger">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/1.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
    <div class="col-sm-4"> 
      <div class="panel panel-success">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/2.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
  </div>
</div><br>

<div class="container">    
  <div class="row">
    <div class="col-sm-4">
      <div class="panel panel-primary">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/1.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
    <div class="col-sm-4"> 
      <div class="panel panel-primary">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/2.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
    <div class="col-sm-4"> 
      <div class="panel panel-primary">
        <div class="panel-heading">BLACK FRIDAY DEAL</div>
        <div class="panel-body"><img src="resources/images/3.jpg" class="img-responsive" style="width:100%" alt="Image"></div>
        <div class="panel-footer">Buy 50 mobiles and get a gift card</div>
      </div>
    </div>
  </div>
</div><br><br>

<footer class="container-fluid text-center">
  <p>Online Store Copyright</p>  
  <form class="form-inline">Get deals:
    <input type="email" class="form-control" size="50" placeholder="Email Address">
    <button type="button" class="btn btn-danger">Sign Up</button>
  </form>
</footer>
</body>
</html>
AddMovie.jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
<link type="text/css" href="<%=request.getContextPath() %>/css/bootstrap.css" rel="stylesheet"/>
</head>
</head>
<body>
<form class="form-inline" role="form" method="post" action='addMoviess.htm' name="MoviesForm" id="moviesForm">
<div class="form-group">
    <label for="mid">Movie ID:</label>
    <input type="text" class="form-control" id="mid" value="${getMovieid}"/>
  </div>
<div class="form-group">
    <label for="mnm">Movie Name:</label>
    <input type="text" class="form-control" id="mnm"/>
  </div> 
  <div class="form-group">
    <label for="mcat">Enter Category:</label>
    <input type="text" class="form-control" id="mcat"/>
  </div>
   <div class="form-group">
    <label for="mqty">Ticket Quantity:</label>
    <input type="text" class="form-control" id="mqty"/>
  </div>
  <div class="form-group">
    <label for="mprice">Ticket Price:</label>
    <input type="text" class="form-control" id="mprice"/>
  </div>
</body>
</html>