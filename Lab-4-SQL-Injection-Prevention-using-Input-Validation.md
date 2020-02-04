### Lab 4.1 SQL Injection Prevention using Input Validation

**Step 1:**

```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1
```

**Step 2:**

```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1'
```

It will Throw an Error

**Step 3:**

Now go the code and fix the code

**Step 4:**

Try to repeat the same and it should show you "Some thing Went Wrong"

**Step 5:**

Now Lets Try with SQLmap and try exploting it.


```
http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1
```

### Lab 4.2 SQL Injection Preventio for Boolean Based

```
sqlmap -u http://localhost:8080/JavaVulnerableLab/vulnerability/forumposts.jsp?postid=1
```

It will throw an Error in the Screen, making it to fail