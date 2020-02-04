### Lab 6: Prepared Statements

**Step 1:**

```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1
```

**Step 2: Look at the forumposts.jsp file**

```java
  Statement stmt = con.createStatement();
  rs=stmt.executeQuery("select * from posts where postid="+postid);
```

**Step 3: Give the below payload**

```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1'
```

**Step 4:Now fix the Error using Prepared Statment**

```java
ResultSet rs =null;
             PreparedStatement pstmt=con.prepareStatement("select * from posts where postid=?");
             pstmt.setString(1, postid);
             rs=pstmt.executeQuery();
```

**Step 5:Verify the Fix **

```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1'
```

**Step 6:Now Lets test the Same with sqlmap**

```
sqlmap -u http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1
```

