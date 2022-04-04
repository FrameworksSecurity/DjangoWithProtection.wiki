_In this section, you're going to learn how to protect a post-type application from malicious javascript code._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/MGf5q8D"><img src="https://i.ibb.co/D8Yg3GD/xss1.png" alt="xss1" border="0"></a>

4. You'll see a simple form, write whatever you want on Title Field, and copy the following code on Description Field:

`<script>alert('Hi, Lack of Security');</script>`

_This script should execute a Pop-Up with the message "**Hi, Lack of Security**", which it's not going to happen because the application is protected._

<a href="https://ibb.co/YfTB7jF"><img src="https://i.ibb.co/c2XhcTS/xss1.jpg" alt="xss1" border="0"></a>

5. Save by clicking on _"**Submit**"._

<a href="https://ibb.co/WGy9KCv"><img src="https://i.ibb.co/dj29KZ4/xssprot1.jpg" alt="xssprot1" border="0"></a>

_As you can see, The Web Application saved the data successfully. The previous code `<script>alert('Hi, Lack of Security');</script>` should have executed a Pop-Up but It was saved as plain text instead._

## Checking Database

_If you need to confirm that the information saved through the previous form is in the Database._

_1. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity just log in again by writing in username **_root_** and clicking on "Go")._

_1a. Expand "**blog.**"_

_1b. Expand "**blog_django.**"_

_1c. Click on "**blog_post.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Xj1zKNT/xss2.png" alt="xss2" border="0"></a>

<a href="https://ibb.co/WDpr20c"><img src="https://i.ibb.co/q0FHrCR/xssprot2.jpg" alt="xssprot2" border="0"></a>

**This means that the text you entered was saved successfully as plain text and not as a script.**

## Applied code to protection

This Web Application Code uses the double brackets "**{{ }}**" _(which are common on Django projects as Templates for XSS protection. On lines 14 and 18, they display the value of what's inside of them and it's sent automatically through a function to prevent these kinds of hacking attacks, you can check it on [blog-> views-> post-> list.html](https://github.com/FrameworksSecurity/DjangoWithProtection/blob/master/blog/views/post/list.html).

<a href="https://ibb.co/RyVsMQx"><img src="https://i.ibb.co/4d5XD46/xssdjango.png" alt="xssdjango" border="0"></a>