# 📋 User Stories – SIGMUI

Complete backlog of user stories for the Smart Urban Mobility Management System.

| ID | Title | Actor | Priority |
|----|-------|-------|----------|
| HU-01 | [User Registration](#hu-01--user-registration) | Citizen | High |
| HU-02 | [Secure Login](#hu-02--secure-login) | Citizen | High |
| HU-03 | [Vehicle Management](#hu-03--vehicle-management) | Administrator | High |
| HU-04 | [Available Zones Query](#hu-04--available-zones-query) | Citizen | High |
| HU-05 | [Slor Reservation](#hu-05--slot-reservation) | Citizen | High |
| HU-06 | (Simulated-Payment) | Citizen | High |
| HU-07 | (Reservation-Cancellation) | Citizen | Medium |
| HU-08 | (Reservation-History) | Citizen | Medium |
| HU-09 | (Zone-Management) | Administrator | High |
| HU-10 | (Administrative-Dashboard) | Administrator | Medium |
| HU-11 | (User-Management) | Administrator | Medium |

---

# HU-01 – User Registration

| IDENTIFIER | HU-01 |
|------------|-------|
| Name | User Registration |
| Description | As a new user, I want to register on the system by entering my personal information, <br> so I can access the platform's features. |
| Acceptance Criteria | 1. The system must allow data entry in a form. <br> 2. It must not allow duplicate email addresses to be registered. <br> 3. It must validate that passwords match. <br> 4. It must display clear error messages. <br> 5. It must confirm successful registration. <br> 6. Comply with password requirements: <br> - Do not exceed 16 characters <br> - Use special characters <br> - Uppercase letters <br> - The password must be alphanumeric. <br> 7. There should be no empty spaces. |
| Mockups | — |
| Author | @JosephGomez8 |

---

# HU-02 – Secure Login

| IDENTIFIER | HU-02 |
|------------|-------|
| Name | Secure Login |
| Description | As a registered user, I want to log in to the system using my email and password, <br> so I can securely access my account and the platform's features. |
| Acceptance Criteria | 1. The system must allow login with email and password. <br> 2. It must validate that the credentials match a registered account. <br> 3. It must generate a JWT token upon successful login. <br> 4. The token must expire after 1 hour. <br> 5. It must display a clear error message if credentials are incorrect. <br> 6. It must not allow access to protected routes without a valid token. <br> 7. There should be no empty fields allowed. |
| Mockups | — |
| Author | @t_vxrgas |

| Criteria | Comment | Made for |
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
| Mockups | — |
| Author | @JosephGomez8 |

| Criteria | Comment | Made for |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

# HU-04 - Available Zones Query

| IDENTIFIER | HU-04 |
|------------|-------|
| Name | Available-Zones-Query |
| Description | As a system administrator, I want to register, edit, and delete vehicles to keep vehicle information up to date on the platform. |
| Acceptance Criteria | 1. The system must allow the registration of a vehicle with its license plate, make, model, and year. <br> 2. The license plate must be unique. <br> 3. The system must allow the editing of existing vehicle information. <br> 4. The system must allow the deletion of a vehicle. <br> 5. The system must display a confirmation message when changes are saved. <br> 6. The system must validate that all required fields are completed. |
| Mockups | — |
| Author | @JosephGomez8 |


| Criteria | COMMENT | MADE FOR |
|------|-------|--------|
|Complete|  |  |
| Consistent |  |
| Negotiable | |
| Valuable |  |
| Estimable | |
| Small | |
| Testable | |

# HU-05 Slot Reservation

| IDENTIFIER | HU-05 |
|------------|-------|
| Name | Slot Reservation |
| Description | As a citizen, I want to reserve a parking spot in an available zone, <br> so I can guarantee my space before arriving. |
| Acceptance Criteria | 1. The system must allow selecting a zone and reserving a spot. <br> 2. It must validate that spots are available before confirming the reservation. <br> 3. It must associate the reservation with the user's registered vehicle. <br> 4. It must display a confirmation message with the reservation details. <br> 5. It must update the zone's available spots after reserving. <br> 6. It must not allow double reservations for the same time slot. <br> 7. There should be no empty fields allowed. |
| Mockups | — |
| Author | @JosephGomez8 @t_vxrgas |

| Criteria | Comment | Made for |
|----------|---------|----------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |

