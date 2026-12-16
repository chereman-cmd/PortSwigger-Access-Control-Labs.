# PortSwigger-Access-Control-Labs.
PortSwigger Web Security Academy – Access Control vulnerabilities and practical lab solutions.

# PortSwigger Web Security Academy – Access Control Labs

## 1. Introduction

In this practical work, I completed three labs from PortSwigger Web Security Academy related to access control.

Access control is used to make sure that users can only access the pages and information they are allowed to use. While working on these labs, I learned how some weaknesses in access control can allow users to access things they are not supposed to.

## 2. Objectives

- To understand how access control works in web applications.
- To learn how to identify access control problems.
- To practice using Burp Suite to inspect and modify HTTP requests.
- To understand how unauthorized access can happen and how to prevent it.

## 3. Tools Used

- PortSwigger Web Security Academy
- Burp Suite
- Web Browser


## 4. Practical Lab Exercises

### Lab 1: User Role Controlled by Request Parameter

 Objective:  To gain admin access by changing a cookie value.

 Methodology: 

1. First, I opened the lab and logged in using the given credentials.
2. Then, I opened Burp Suite and intercepted the HTTP request.
3. I checked the request and found a cookie with the value `Admin=false`.
4. I changed the value from `Admin=false` to `Admin=true`.
5. After that, I forwarded the modified request.
6. I was able to access the admin panel and delete the user Carlos.

 Finding: 

I found that the website was using a cookie to check whether a user was an administrator. Since I could change the cookie myself, I was able to get admin access without having the proper permission.

 Evidence: 
![Lab 1](screenshots/lab1.png)

![Lab 1 Solved](screenshots/lab1solved.png)


### Lab 2: User ID Controlled by Request Parameter with Unpredictable User IDs

 Objective:  To access another user's account by changing the user ID in the request.

 Methodology: 

1. First, I logged into the website using my account.
2. I opened Burp Suite and intercepted the request when accessing my account.
3. I checked the request and found the user ID parameter.
4. I looked through the website to find Carlos's user ID.
5. I replaced my user ID with Carlos's UUID using Burp Suite Repeater.
6. I sent the modified request and was able to view Carlos's account information.
7. Finally, I found his API key and used it to complete the lab.

 Finding: 

The website did not properly check whether the logged-in user had permission to access the requested account. Because of this, I could change the user ID and access another user's information.

 Evidence:
![Lab 2](screenshots/lab2.png)

![Lab 2 Solved 1](screenshots/lab2solved1.png)

![Lab 2 Solved 2](screenshots/lab2solved2.png)


### Lab 3: URL-Based Access Control Can Be Circumvented
 
 Objective:  To bypass the website's access restrictions by modifying an HTTP header.

 Methodology: 

1. First, I opened the lab and explored the available pages.
2. I found that the admin page was located at `/admin`.
3. I intercepted an HTTP request using Burp Suite.
4. I added the header `X-Original-URL: /admin` to the request.
5. After forwarding it, I was able to access the admin page.
6. Next, I changed the header to `X-Original-URL: /admin/delete`.
7. I added Carlos as the username in the request and sent it.
8. The request was successful, and the lab was marked as solved.

 Finding: 

I found that the website was not properly checking access restrictions when the `X-Original-URL` header was used. This allowed me to reach the admin functionality without normal authorization.
 
 Evidence: 

![Lab 3](screenshots/lab3.png)
![Lab 3 Solved](screenshots/lab3solved.png)

## 6. Conclusion

After completing these three labs, I understood more about access control vulnerabilities and how they can affect web applications.

I practiced using Burp Suite to intercept and modify HTTP requests. I also learned that small mistakes in checking user permissions can allow someone to access another user's account or administrative pages.

Overall, this practical work helped me improve my understanding of web application security and the importance of proper access control.
