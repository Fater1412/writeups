


Platform: PortSwigger Web Security Academy  
Lab: Blind SQL injection with conditional responses  
Difficulty: Practitioner  
Vulnerability: Blind SQL Injection  
Tools Used: Burp Suite, Burp Repeater, Burp Intruder



Introduction :

SQL Injection is a vulnerability that occurs when an application uses user input directly in a database query without properly validating or handling it.

In a normal SQL injection attack, the application might display database information directly on the webpage. However, this is not always the case.

In this lab, I worked with a type of SQL injection known as **Blind SQL Injection**.

Here, the application does not display the results of the database query or any SQL error messages. Instead, it behaves differently depending on whether a particular condition is true or false.

The objective was to exploit this behaviour to recover the password of the `administrator` account and log in successfully.

## Step 1: Understanding the Application

I started by opening the lab on PortSwigger Web Security Academy.

The application was an online shopping website.

After opening the homepage, I inspected the HTTP requests using Burp Suite.

Burp Suite is a web security testing tool that allows us to intercept, inspect, and modify requests sent between a browser and a web server.

While inspecting the requests, I noticed a cookie named:

```text
TrackingId
```

Cookies are small pieces of data stored by the browser and sent to the server with requests.

The application used this cookie for analytics and included its value in a database query.

This was interesting because if the application directly inserted the cookie value into an SQL query without proper handling, it could potentially be vulnerable to SQL injection.

## Step 2: Intercepting the Request Using Burp Suite

I enabled Burp Suite's proxy and opened the website through the browser.

I then intercepted a request to the homepage.

Inside the HTTP request, I found the following cookie:

```http
Cookie: TrackingId=xyz
```

The value `xyz` is used here as an example of the original cookie value.

I sent the request to Burp Repeater by right-clicking it and selecting **Send to Repeater**.

Repeater allows us to modify a request and send it multiple times without having to reload the webpage.

I decided to use it to test whether the cookie was vulnerable to SQL injection.

## Step 3: Testing for SQL Injection

My first test was to modify the TrackingId cookie.

I appended a single quote and a simple SQL condition.

**First payload:**

```sql
xyz' AND '1'='1
```

The complete cookie became:

```http
TrackingId=xyz' AND '1'='1
```

After sending the request, I observed that the webpage displayed:

```text
Welcome back
```

Next, I changed the condition to something that would always be false.

**Second payload:**

```sql
xyz' AND '1'='2
```

This time, the `Welcome back` message disappeared.

This was an important discovery.

It indicated that the application behaved differently depending on whether the SQL condition was true or false.

I had found a way to test database conditions through the application's response.

This confirmed the presence of a blind SQL injection vulnerability.

## Step 4: Checking Whether the Users Table Exists

After confirming the vulnerability, I wanted to find out whether the database contained a table named `users`.

I modified the cookie again.

**Payload:**

```sql
xyz' AND (SELECT 'a' FROM users LIMIT 1)='a
```

The query attempts to retrieve a value from the `users` table.

If the table exists and contains at least one row, the condition evaluates to true.

After sending the request, the `Welcome back` message appeared.

This suggested that the `users` table existed.

I then wanted to confirm whether the table contained an account named `administrator`.

**Payload:**

```sql
xyz' AND (SELECT 'a' FROM users WHERE username='administrator')='a
```

The response again displayed `Welcome back`.

This confirmed that the administrator account existed in the database.

## Step 5: Finding the Password Length

Now that I knew the administrator account existed, my next objective was to find its password.

Since the application did not display database results directly, I had to retrieve the password indirectly.

I started by checking the length of the password.

For this, I used the SQL `LENGTH()` function.

**Payload:**

```sql
xyz' AND (SELECT 'a' FROM users WHERE username='administrator' AND LENGTH(password)>1)='a
```

The condition checks whether the administrator's password contains more than one character.

The response displayed `Welcome back`, meaning the condition was true.

I gradually increased the number.

For example:

```sql
LENGTH(password)>2
```

Then:

```sql
LENGTH(password)>3
```

I continued this process until the condition became false.

When the condition stopped being true, I could determine the password length.

The lab's administrator password was 20 characters long.

This step showed how even basic SQL functions can be used to retrieve information from a database without directly viewing the query results.

## Step 6: Extracting the Password One Character at a Time

Knowing the password length was not enough. I still needed to discover the actual password.

I used the SQL `SUBSTRING()` function.

This function extracts a specific character from a string.

For example:

```sql
SUBSTRING(password,1,1)
```

Extracts the first character of the password.

Similarly:

```sql
SUBSTRING(password,2,1)
```

Extracts the second character.

I used the following payload to test whether the first character was `a`.

```sql
xyz' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='a
```

If the first character was actually `a`, the SQL condition would be true and the webpage would display `Welcome back`.

If it was incorrect, the message would disappear.

However, testing every possible character manually would take a long time.

I decided to automate the process using Burp Intruder.

## Step 7: Using Burp Intruder to Automate Password Extraction

I sent the modified request to Burp Intruder.

Intruder is a Burp Suite tool that automates sending multiple requests with different payloads.

I selected the final `a` in the SQL query and marked it as the payload position.

The request looked like this:

```sql
TrackingId=xyz' AND (SELECT SUBSTRING(password,1,1) FROM users WHERE username='administrator')='§a§
```

The `§` symbols indicate where Intruder should insert different values.

Next, I configured the payload list.

The lab specified that the password contained only lowercase letters and numbers.

Therefore, I used:

```text
a-z
0-9
```

This allowed Intruder to automatically test different characters.

I also configured the **Grep - Match** setting to look for:

```text
Welcome back
```

This made it easier to identify the correct character.

When Intruder found a response containing `Welcome back`, I knew that the character used in that request was correct.

## Step 8: Recovering the Remaining Characters

After finding the first character, I repeated the same process for the remaining positions.

For the second character, I changed:

```sql
SUBSTRING(password,1,1)
```

To:

```sql
SUBSTRING(password,2,1)
```

For the third character:

```sql
SUBSTRING(password,3,1)
```

I continued this process until I had recovered all 20 characters.

Each successful match gave me another character of the administrator's password.

This was the most time-consuming part of the lab, but it demonstrated how automated tools can make blind SQL injection much more practical.

## Step 9: Logging in as Administrator

After recovering the complete password, I returned to the original website.

I opened the **My Account** page and used the recovered credentials:

```text
Username: administrator
Password: [Recovered password]
```

I submitted the login form and successfully accessed the administrator account.

The lab was marked as solved.

This confirmed that I had successfully exploited the blind SQL injection vulnerability and retrieved sensitive information from the database.

---

## Conclusion

This lab helped me understand how SQL injection can still be exploited even when an application does not directly display database information.

The most interesting part was using the application's response as an indicator of whether a SQL condition was true or false.

Instead of directly retrieving the password, I had to extract it one character at a time.

I also got practical experience with Burp Suite, particularly Repeater and Intruder, and understood how they can be used together during web application security testing.

### Tools and Concepts Used

| Tool / Concept | Purpose |
|---|---|
| Burp Suite Proxy | Intercepting HTTP requests |
| Burp Repeater | Manually modifying and testing requests |
| Burp Intruder | Automating payload testing |
| SQL Injection | Manipulating database queries |
| Blind SQL Injection | Extracting information through application behaviour |
| `LENGTH()` | Determining password length |
| `SUBSTRING()` | Extracting individual characters |
| Grep - Match | Identifying successful responses |

### Key Learnings

1. SQL injection can exist even when database results are not displayed.
2. Small differences in HTTP responses can reveal important information.
3. SQL functions such as `LENGTH()` and `SUBSTRING()` can help extract sensitive data.
4. Burp Repeater is useful for manually testing payloads.
5. Burp Intruder can automate repetitive testing and save time.
6. Proper input handling and parameterized queries are important for preventing SQL injection.

**Final takeaway:** This lab helped me understand that an attacker does not always need direct access to database output. Sometimes, even a simple difference in how an application responds can be enough to extract sensitive information.