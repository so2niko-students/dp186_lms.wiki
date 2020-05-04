Use this link to go to the Login page <br>
[Login page](http://localhost:3000/login)

![Login page](https://github.com/staspitsyk/lms_wiki_images/blob/master/login.png)

Login page contains<br>
### 2 input fields
* email
* password
### 1 button
* submit<br> 
### 1 link
* Forgot password? <br>

<b>email</b> field expects a valid email <br>
<b>password</b> field expects a string, that should be 6 or more symbols, it can contain any symbol.

After click on <b>submit button</b> request will be sended to server in case of valid input fields.<br>
If fields are not valid, you will receive next message.
![Wrong email or password](https://github.com/staspitsyk/lms_wiki_images/blob/master/wrong%20password.png)
If process of login was successful, you will be redirected to
[dashboard](http://localhost:3000/dashboard)(It contains no UI content now 04.05.2020)<br>
If process of login was successful server will send back a response. Response contains 1 field - <b>token</b>.
Token will be saved in Local Storage
![[Headers]](https://github.com/staspitsyk/lms_wiki_images/blob/master/login%20headers.png)
![Token details](https://github.com/staspitsyk/lms_wiki_images/blob/master/token%20details.png)

After click on <b>Forgot password?</b> link, you will be redirect to [Recovery password page](http://localhost:3000/recoveryPass)(It contains no UI content now 04.05.2020)