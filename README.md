## 2. cookie_session_auth source code
Run the server: node app.js
a. register
Bước 1: Open Postman and create a POST request to:
`http://localhost:3000/auth/register`
- select body, select raw
- Enter: {Username: `admin`, Password: `12345`}
- Send the request.
- Check the response (e.g., 200 OK with "welcome" message).
- results: { message: 'User registered successfully!' }
- ![register test](cookie_session_auth/public/results/auth_register1.png)

Bước 2: Open MongoDB Compass
Bước 3: connect localhost
bước 4: select database sessionAuth
bước 5: 
5.1 select collection users
- ![MongoDB collection users Test](cookie_session_auth/public/results/auth_register2.png)
5.2 select collection sessions
- ![MongoDB collection sessions Test](cookie_session_auth/public/results/auth_register3.png)

b. login
Bước 1: Open Postman and create a POST request to:
`http://localhost:3000/auth/login`
- select body, select raw
- Enter: {Username: `admin`, Password: `12345`}
- Send the request.
- Check the response (e.g., 200 OK with "welcome" message).
- results:{ message: 'Login successful!' }
- ![login test](cookie_session_auth/public/results/auth_login1.png)

Bước 2: Open MongoDB Compass
Bước 3: connect localhost
bước 4: select database sessionAuth
bước 5: select collection sessions
- ![MongoDB collection sessions Test](cookie_session_auth/public/results/auth_login2.png)

c. profile
Bước 1: Open Postman and create a GET request to:
`http://localhost:3000/auth/profile`
Bước 2: Send the request.
- Check the response (e.g., 200 OK with "welcome" message).
- results:Hiện thông tin về username:`admin`
- ![profile test](cookie_session_auth/public/results/auth_profile.png)

d. logout
Bước 1: Open Postman and create a GET request to:
`http://localhost:3000/auth/logout`
Bước 2: Send the request.
- Check the response (e.g., 200 OK with "welcome" message).
- results:{ message: 'Logout successful!' }
- ![logout test](cookie_session_auth/public/results/auth_logout1.png)

Bước 2: Open MongoDB Compass
Bước 3: connect localhost
bước 4: select database cookieApp
bước 5: select collection cookies
- ![MongoDB collection sessions Test](cookie_session_auth/public/results/auth_logout2.png)

