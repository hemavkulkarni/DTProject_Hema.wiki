
1.	Create Maven Project
2.	Right Click on project  PropertiesDeployment Assembly->Add->Java Build path entriesNextSelect Mavel Dependencies
3.	Java Build path
a.	Add Library->Add JRE System LibraryWorkspace default JRE (jdk1.8.0_45)
b.	Add LibraryServer Runtimeapache-tomcat-8.0.33
c.	Add LibraryMaven Managed Dependencies (If not done in step1)
4.	Java Compiler->check for jdk 1.8
5.	Project Facets->check for jdk1.8
6.	Verify Apache server is getting started
7.	Add jsp pages for ex. Landing Page, Login, Register, Contact Us, About Us. Add webpages using Bootstrap features. 
<link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>

Implement Bootstrap features for ex. Template, Navbar,slider,datatable
8.	Add servlet and servlet mapping in web.xml
9.	Run Project->Run as ->Run on Server