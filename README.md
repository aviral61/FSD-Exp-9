 Experiment-9

## Title: Implement Authentication using Tokens

---

# 1. Aim

To design and implement a **secure authentication system using Python Flask** that supports multiple authentication methods including **Basic Authentication, Custom Token Authentication, and JWT (JSON Web Token) Authentication**, and to test the APIs using **Postman**.

---

# 2. Theory

Authentication is the process of verifying the identity of a user or system before granting access to protected resources. In web applications, authentication ensures that only authorized users can access sensitive data or services.

### 1. Basic Authentication

Basic Authentication is a simple authentication mechanism where the **username and password are sent in the Authorization header** of an HTTP request. The credentials are encoded using **Base64 encoding**. Although easy to implement, it is less secure unless used with **HTTPS** because credentials can be intercepted.

### 2. Token-Based Authentication

Token-based authentication improves security by generating a **token after successful login**. Instead of sending credentials for every request, the client sends the token in a **custom HTTP header** (for example, `x-auth-token`). The server verifies the token before granting access.

Advantages:

* Reduces repeated credential transmission
* Stateless authentication
* Faster request validation

### 3. JSON Web Token (JWT) Authentication

JWT is a widely used authentication mechanism where the server generates a **digitally signed token** after successful login. The token contains encoded user information and is sent by the client in the **Authorization header as a Bearer token**.

Structure of JWT:

* **Header** – algorithm and token type
* **Payload** – user data
* **Signature** – verifies token integrity

JWT enables **secure, stateless, and scalable authentication** commonly used in REST APIs.

In this experiment, a Flask backend server was implemented to demonstrate these authentication mechanisms and tested using **Postman API testing tool**.

---

# 3. Steps / Procedure

1. Install **Python and required libraries** such as Flask and Flask-JWT-Extended.
2. Create a **Flask backend application** in VS Code.
3. Implement **Basic Authentication** using the Authorization header.
4. Implement **Simple Token Authentication** by generating a token after login and validating it using a custom header (`x-auth-token`).
5. Implement **JWT Authentication** using the Flask-JWT-Extended library.
6. Create API endpoints:

   * `/basic-protected`
   * `/token-login`
   * `/token-protected`
   * `/jwt-login`
   * `/jwt-protected`
7. Run the Flask server locally.
8. Test all APIs using **Postman** by sending appropriate headers and request bodies.
9. Capture screenshots of successful authentication responses.
10. Push the project to **GitHub** and deploy the application on **Render platform**.
11. Submit the **code, README, and screenshots** as a ZIP file.

---

# 4. Learning Outcomes

After completing this experiment, the following learning outcomes were achieved:

1. Understood the concept of **authentication and API security**.
2. Learned how to implement **Basic Authentication in Flask**.
3. Implemented **token-based authentication using custom headers**.
4. Learned the working and structure of **JSON Web Tokens (JWT)**.
5. Gained hands-on experience with **Flask REST API development**.
6. Learned how to **test APIs using Postman**.
7. Understood how authentication improves **security in modern web applications**.
8. Gained experience in **deploying backend applications on cloud platforms** like Render.


<img width="1920" height="1080" alt="Screenshot 2026-03-06 144521" src="https://github.com/user-attachments/assets/05669a73-98e8-48c7-9da9-3fbcebd867ed" />
<img width="1920" height="1080" alt="Screenshot 2026-03-06 144416" src="https://github.com/user-attachments/assets/a2d5509a-8ebd-48ff-984f-238926fb13de" />
<img width="1920" height="1080" alt="Screenshot 2026-03-06 144248" src="https://github.com/user-attachments/assets/686c9578-0fa3-4b26-8533-ee94fb9da06f" />
<img width="1920" height="1080" alt="Screenshot 2026-03-06 144048" src="https://github.com/user-attachments/assets/1d060f73-6244-4efa-86c8-215ba35e9600" />
<img width="1920" height="1080" alt="Screenshot 2026-03-06 143640" src="https://github.com/user-attachments/assets/2cab274e-8c61-4a08-8761-f926c935e025" />

<img width="1897" height="1064" alt="Screenshot 2026-03-06 142010" src="https://github.com/user-attachments/assets/328e790a-18f1-4434-8058-179b31ddd36a" />


Above are the screenshots for the experiment-9
