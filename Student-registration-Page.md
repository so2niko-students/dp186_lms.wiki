Student registration Page link is dynamic. Url link consists of <b>http://localhost:3000/student-registration/</b> and unique group token that each group in LMS has

### Examples<br>
<b>localhost:3000/student-registration/$2b$05$943T3yvmEEZBoMBwdaNLwOVRWLHVXHjkgAS.lbtw.9tBUPob0CuIi</b>

<b>localhost:3000/student-registration/$2b$05$vY57mlM5GvlDOnAJ7jeaEuAlzr.xhdXSW0YrAv5CJ4ASZ3ipLzislash6</b>

<b>localhost:3000/student-registration/$2b$05$9Y57mlM5GvlDOnAJ7jeaEuAlzr.xhdXSW0YrAv5CJ4ASZ3ipLzislashi</b>

If you already installed [lms_back](https://github.com/so2niko/dp186_lms_back) and used these commands at your terminal<br>
<b>npm run migrate</b><br>
<b>npm run seed</b><br>

You can use these links for registering students for 3 different groups<br>

Student registration page contains<br>
### 8 input fields
* Name in English
* Surname in English
* Name in Ukrainian
* Surname in Ukrainian
* Email
* Phone number
* Password
* Confirm password
### 1 button
* Create account<br> 

<b>Name in English</b> field expects string, that starts with upper case. Length of the string should be 1 or more symbols. String can contain <b>A-Z</b> symbols at first letter and <b>a-z</b> symbols at other next letters. Other symbols are considered as invalid<br><br>
<b>Surname in English</b> field expects string, that starts with upper case. Length of the string should be 1 or more symbols. String can contain <b>A-Z</b> symbols at first letter and <b>a-z</b> symbols at other next letters. Other symbols are considered as invalid<br><br>
<b>Name in Ukrainian</b> field expects string, that starts with upper case. Length of the string should be 1 or more symbols. String can contain <b>А-ЯІЇЄ</b> symbols at first letter and <b>а-яіїє</b> symbols at other next letters. String should not contain <b>ЫЭЪЁ</b> symbols at first letter and <b>ыэъё</b> symbols at other next letters. Other symbols are considered as invalid <br><br>
<b>Surname in Ukrainian</b> field expects string, that starts with upper case. Length of the string should be 1 or more symbols. String can contain <b>А-ЯІЇЄ</b> symbols at first letter and <b>а-яіїє</b> symbols at other next letters. String should not contain <b>ЫЭЪЁ</b> symbols at first letter and <b>ыэъё</b> symbols at other next letters. Other symbols are considered as invalid <br><br>
<b>Email</b> field expects a valid email <br><br>
<b>Phone number</b> expects valid phone number in format +380960104688 <br><br>
<b>Password</b> field expects a string, that should be 6 or more symbols, it can contain any symbol.<br><br>
<b>Confirm password</b> field expects a string, that exactly matches Password field <br><br>
