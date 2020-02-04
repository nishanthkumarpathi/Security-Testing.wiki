### Lab1: HTML Injection into a Form

**Step 1: Visit the Below URL**

`http://localhost:8080/JavaVulnerableLab/Vulnerability/forum.jsp`


**Step 2: Create a POST**

Title : About Hacking

Message : 

```html
<h1 style="color:red"> Testing </h1>
```


**Step 3: Understand the Below Two files**

* forumposts.jsp
* forum.jsp

**Analysis**

Selecting the Post from the Database

```java
rs=stmt.executeQuery("select * from posts where postid="+postid);
```


Displaying them With out any Validation

```java
if(rs != null && rs.next())
              {
                out.print("<b style='font-size:22px'>Title:"+rs.getString("title")+"</b>"); 
                out.print("<br/>-  Posted By "+rs.getString("user")); 
                out.print("<br/><br/>Content:<br/>"+rs.getString("content")); 
              }
```

* forum.jsp

**Analysis**