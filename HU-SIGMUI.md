# 📋 User Stories – SIGMUI

Complete backlog of user stories for the Smart Urban Mobility Management System.

| ID | Title | Actor | Priority |
|----|-------|-------|----------|
| [HU-00](#hu-00--home-page) | Home Page | Citizen | High |
| [HU-01](#hu-01--user-registration) | User Registration | Citizen | High |
| [HU-02](#hu-02--secure-login) | Secure Login | Citizen | High |
| [HU-02.1](#hu-02.1--forgot-password) | Forgot Password | Citizen | High |
| [HU-02.2](#hu-02.1--reset-password) | Reset Password | Citizen | High |
| [HU-03](#hu-03--vehicle-management) | Vehicle Management | Administrator | High |
| [HU-03.1](#hu-03.1--add-vehicle) | Add Vehicle | Citizen | High |
| [HU-03.2](#hu-03.1--remove-vehicle) | Remove Vehicle | Citizen | High |
| [HU-04](#hu-04--available-zones-query) | Available Zones Query | Citizen | High |
| [HU-05](#hu-05--slot-reservation) | Slot Reservation | Citizen | High |
| [HU-06](#hu-06--simulated-payment) | Simulated Payment | Citizen | High |
| [HU-07](#hu-07--cancellation-of-reservation ) | Cancellation of reservation  | Citizen | Medium |
| [HU-08](#hu-08--reservation-history) | Reservation History | Citizen | Medium |
| [HU-09](#hu-09--zone-management) | Zone Management | Administrator | High |
| [HU-10](#hu-10--administrative-dashboard) | Administrative Dashboard | Administrator | Medium |
| [HU-11](#hu-11--user-management) | User Management | Administrator | Medium |

---
# HU-00 – Home Page

| IDENTIFIER | HU-00 |
|------------|-------|
| Name | Home Page |
| Description | As a user of the parking system, I want to access the system’s home page to view general information and navigate to the various features. |
| Acceptance Criteria | 1. When logging into the system, the user should see the home page. 2. The page should display: <br> - System name. <br> - Navigation menu (Add vehicle, Remove vehicle, Check-in, etc.) <br> - General information or summary. <br> 3. The user must be able to easily navigate to: <br> - Add vehicle. <br> - Remove vehicle. <br> - Check-in/check-out. <br> - Space availability <br> 4. The interface must be clear, organized, and easy to use. <br> 5. The system must load the page without errors. |
| Mockups |  |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-01 – User Registration

| IDENTIFIER | HU-01 |
|------------|-------|
| Name | User Registration |
| Description | As a new user, I want to register on the system by entering my personal information, <br> so I can access the platform's features. |
| Acceptance Criteria | 1. The system must allow data entry in a form. <br> 2. It must not allow duplicate email addresses to be registered. <br> 3. It must validate that passwords match. <br> 4. It must display clear error messages. <br> 5. It must confirm successful registration. <br> 6. Comply with password requirements: <br> - It must have 8 characters <br> - Do not exceed 12 characters <br> - Use special characters <br> - Uppercase letters <br> - The password must be alphanumeric. <br> 7. There should be no empty spaces. |
| Mockups | <img width="600" alt="Log-in" src="https://github.com/user-attachments/assets/f217b82d-0fa8-409c-8398-8ff185ac5f95" /> |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |


---

# HU-02 – Secure Login

| IDENTIFIER | HU-02 |
|------------|-------|
| Name | Secure Login |
| Description | As a registered user, I want to log in to the system using my email and password, <br> so I can securely access my account and the platform's features. |
| Acceptance Criteria | 1. The system must allow login with email and password. <br> 2. It must validate that the credentials match a registered account. <br> 3. It must display a clear error message if credentials are incorrect. <br> 4. There should be no empty fields allowed. |
| Mockups | — |
| Author | @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

## HU-02.1 – Forgot Password

| IDENTIFIER | HU-02.1 |
|------------|-------|
| Name | Forgot Password |
| Description | As a registered user of the system, I want to be able to reset my password when I have forgotten it so that I can securely access my account again. |
| Acceptance Criteria | 1. The system must display a “Forgot my password” link or button on the login screen. <br> 2. When clicked, the system must request the user's registered email address. <br> 3. The system must validate that the email address exists in the database. <br> 4. If the email address is valid, the system must send a password recovery link to the user's email address. <br> 5. The link must direct the user to a screen where they can create a new password. |
| Mockups | — |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

## HU-02.2 – Reset Password 

| IDENTIFIER | HU-02.2 |
|------------|-------|
| Name | Reset Password |
| Description | As the user of the system who requested password recovery, I want to be able to create a new secure password to regain access to my account. |
| Acceptance Criteria | 1. The system must display a form to reset the password when accessing from the link sent to the email. <br> 2. The form must contain the following fields: <br> * New password <br> * Confirm Password <br> 3. The system must validate that both passwords match. <br> 4. The system must validate that the password complies with security policies: <br> - It must have 8 characters <br> - Do not exceed 12 characters <br> - Use special characters <br> - Uppercase letters <br> - The password must be alphanumeric. <br> 5. If the password is valid, the system must save the new password in the database. <br> 6. The system must display a confirmation message indicating that the password was successfully updated. <br> 7. The user must be able to log in with the new password. <br> 8. The recovery link must expire after a certain amount of time for security reasons. <br> 9. The system must display a “Return to login” link or button after the user resets their password, which will redirect them to the login screen. |
| Mockups | — |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---


# HU-03 – Vehicle Management

| IDENTIFIER | HU-03 |
|------------|-------|
| Name | Vehicle Management |
| Description | As a system administrator, I want to register, edit, and delete vehicles, <br> so I can keep vehicle information up to date on the platform. |
| Acceptance Criteria | 1. The system must allow the registration of a vehicle with its license plate, make, model, and year. <br> 2. The license plate must be unique. <br> 3. The system must allow the editing of existing vehicle information. <br> 4. The system must allow the deletion of a vehicle. <br> 5. The system must display a confirmation message when changes are saved. <br> 6. The system must validate that all required fields are completed. |
| Mockups | <img width="600" alt="Gestión de Vehículos" src="https://github.com/user-attachments/assets/b25a054d-185c-4b62-a669-7352f035023a" /> |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

## HU-03.1 – Add vehicle

| IDENTIFIER | HU-03.1 |
|------------|-------|
| Name | Add Vehicle |
| Description | As a user of the parking system, I would like to register a vehicle on the platform so that I can manage its entry, exit, and monitoring within the parking lot. |
| Acceptance Criteria | 1. The user must be able to enter the vehicle's information: <br> - License plate number. <br> - Vehicle type. <br> - Vehicle make. <br> - Vehicle model. <br> - Vehicle year. <br> 2. The system must validate: <br> - That the license plate is not empty. <br> - That the license plate is not already registered. <br> 3. Upon saving: <br> - The vehicle is successfully stored in the database. <br> - A confirmation message is displayed (e.g., “Vehicle successfully added”). <br> 4. In case of an error: <br> - A message indicating the problem is displayed |
| Mockups |  |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

## HU-03.2 – Remove Vehicle

| IDENTIFIER | HU-03.2 |
|------------|-------|
| Name | Remove Vehicle |
| Description | As a user of the parking system, I want to remove a registered vehicle to keep the database up to date and remove vehicles that no longer use the service. |
| Acceptance Criteria | 1. The user must be able to select the vehicle to be deleted using the license plate number. <br> 2. The system must display a confirmation message before deleting: <br> “Are you sure you want to delete this vehicle?” <br> 3. Upon confirmation: <br> - The vehicle is successfully deleted from the database <br> - A success message is displayed <br> “Vehicle successfully deleted” <br> 4.  The system must verify: <br> - That the vehicle exists <br> - That the vehicle exists <br> 5. In case of an error: <br> - A message indicating the problem is displayed |
| Mockups |  |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-04 – Available Zones Query

| IDENTIFIER | HU-04 |
|------------|-------|
| Name | Available Zones Query |
| Description | As a citizen, I want to consult the available parking zones on the platform, <br> so I can choose the most convenient one for my needs. |
| Acceptance Criteria | 1. The system must allow users to register a vehicle with its license plate number, make, model, and year. <br> 2. The license plate number must be unique within the system. <br> 3. The system must allow users to edit the information of a registered vehicle. <br> 4. The system must allow users to delete a vehicle associated with their account. <br> 5. The system must validate that the required fields are complete. <br> 6. The system must display a confirmation message when an action is performed correctly. <br> 7. The system must display an updated list of available zones. <br> 8. Each zone must include name, location, and status (available/unavailable). <br> 9. The system must indicate the number of available spaces per zone. <br> 10. The information must be updated automatically or when the page is refreshed. <br> 11. If there are no areas available, the system must display a clear message to the user. <br> 12. The system must correctly handle connection errors by displaying an informational message. <br> 13. The interface must be clear and understandable to the user. |
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-05 – Slot Reservation

| IDENTIFIER | HU-05 |
|------------|-------|
| Name | Slot Reservation |
| Description | As a citizen, I want to reserve a parking spot in an available zone, <br> so I can guarantee my space before arriving. |
| Acceptance Criteria | 1. The system must allow selecting a zone and reserving a spot. <br> 2. It must validate that spots are available before confirming the reservation. <br> 3. It must associate the reservation with the user's registered vehicle. <br> 4. It must display a confirmation message with the reservation details. <br> 5. It must update the zone's available spots after reserving. <br> 6. It must not allow double reservations for the same time slot. |
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-06 – Simulated Payment

| IDENTIFIER | HU-06 |
|------------|-------|
| Name | Simulated Payment |
| Description | As a citizen, I want to pay for my parking stay through the platform, <br> so I can complete my reservation without using cash. |
| Acceptance Criteria | 1. The system must display the total amount to pay before confirming. <br> 2. It must simulate the payment process and confirm the transaction. <br> 3. It must generate a payment receipt after confirmation. <br> 4. It must update the reservation status to "Paid" after payment. <br> 5. It must display an error message if the simulated payment fails. <br> 6. Payment status must be one of: Pending, Paid or Cancelled. |
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-07 – Cancellation of Reservation 

| IDENTIFIER | HU-07 |
|------------|-------|
| Name | Cancellation of Reservation |
| Description | As a user of the system, I want to cancel a reservation I made to free up space and avoid unnecessary charges.|
| Acceptance Criteria | 1. The system must allow the user to view their active reservations. <br> 2. The user must be able to select a reservation and cancel it.  <br> 3. The system must request confirmation before performing the cancellation. <br> 4. The system must change the status of the reservation to “Canceled.” <br>  5. The system must automatically release the reserved space. <br> 6. The user must receive a notification or confirmation message. <br> 7. If the reservation has already expired or been used, cancellation should not be allowed. <br> 8. The system must apply the defined cancellation policies (if there are time limits). <br> 9. The cancellation must be reflected immediately in the system. 
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-08 – Reservation History

| IDENTIFIER | HU-08 |
|------------|-------|
| Name | Reservation History |
| Description | As a registered user, I want to view my past reservations, <br> so I can keep track of my activity on the platform. |
| Acceptance Criteria | 1. The system must display a list of all the user's reservations. <br> 2. It must show the zone, date, duration and payment status for each reservation. <br> 3. It must allow filtering reservations by status (Pending, Paid, Cancelled). <br> 4. It must display a message when there are no reservations yet. <br> 5. It must be accessible only to authenticated users. <br> 6. It must not allow access to other users' reservation history. |
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-09 – Zone Management

| IDENTIFIER | HU-09 |
|------------|-------|
| Name | Zone Management |
| Description | As a system administrator, I want to manage the system zones to keep the information and availability of each zone up to date. |
| Acceptance Criteria | 1. The system must allow the creation of a new zone with a name, location, and capacity. <br> 2. The system must allow the editing of information for an existing zone. <br> 3. The system must allow the deletion of a zone (if it has no active reservations). <br> 4. Each zone must have a unique identifier. <br>  5. The system must validate that the required fields are complete. <br> 6. The system must allow the maximum capacity of the zone to be defined. <br> 7. The system must display the status of the zone (active/inactive). <br> 8. The system must prevent the deletion of a zone if it has active reservations. <br> 9. The system must display a confirmation message when saving changes. <br> 10. Changes made must be reflected immediately in the system.
| Mockups | — |
| Author | @JosephGomez8 |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---
# HU-10 – Administrative Dashboard

| IDENTIFIER | HU-10 |
|------------|-------|
| Name | Administrative Dashboard |
| Description | As an administrator, I want to view the system's key metrics on a dashboard, <br> so I can monitor platform activity and performance. |
| Acceptance Criteria | 1. The system must display total active reservations. <br> 2. It must show total revenue from simulated payments. <br> 3. It must display zone occupancy rates. <br> 4. It must show the number of registered users. <br> 5. It must be accessible only to users with administrator role. <br> 6. It must update data without requiring a full page reload. |
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

---

# HU-11 – User Management

| IDENTIFIER | HU-11 |
|------------|-------|
| Name | User Management |
| Description | As the system administrator, I want to manage registered users to control access and keep the platform information up to date. |
| Acceptance Criteria | 1. The system must allow the list of registered users to be viewed. <br> 2. The system must allow a new user to be created. <br> 3. The system must allow the information of an existing user to be edited. <br> 4. The system must allow a user to be deactivated or deleted. <br>  5. The system must validate that the email address is unique. <br> 6. The system must display the user's status (active/inactive). <br> 7. The system must request confirmation before deleting or deactivating a user. <br> 8. Changes made must be reflected immediately in the system. <br> 9. Only administrators can access this functionality.
| Mockups | — |
| Author | @JosephGomez8 <br> @t_vxrgas |

Review

| Criteria | Comment | Made by |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

