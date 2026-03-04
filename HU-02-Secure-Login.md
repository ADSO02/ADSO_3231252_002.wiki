| IDENTIFIER | HU-02 |
|------------|-------|
| Name | Secure Login |
| Description | As a registered user, I want to log in to the system using my email and password, <br> so I can securely access my account and the platform's features. |
| Acceptance Criteria | 1. The system must allow login with email and password. <br> 2. It must validate that the credentials match a registered account. <br> 3. It must generate a JWT token upon successful login. <br> 4. The token must expire after 1 hour. <br> 5. It must display a clear error message if credentials are incorrect. <br> 6. It must not allow access to protected routes without a valid token. <br> 7. There should be no empty fields allowed. |
| Mockups | — |
| Author | @t_vxrgas |