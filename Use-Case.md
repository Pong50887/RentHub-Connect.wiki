# RentHub Connect Use Case Diagram
![RentHub-Use Case Diagram drawio](https://github.com/user-attachments/assets/f7c13e7f-a48a-4b31-9dbf-8c07b2bb7aa7)

## Use Case ID: RH_001
**Use case name:** View announcements  
**Actor:** Visiting User, Renter  
**Main Scenario:** A visiting user or renter views announcements from the admin.

**Basic Flow:**
1. The user visits the system.
2. The system displays announcements in the announcement section on the home page.
3. The user views the announcements.

**Alternative Scenario:** No announcements are available.

**Alternative Flow:**
1. The user visits the system.
2. The system indicates that there are no announcements available.


## Use Case ID: RH_002
**Use case name:** Pay Rental  
**Actor:** Renter  
**Main Scenario:** The renter makes a rental payment through the system.

**Basic Flow:**
1. The renter navigates to the payment section.
2. The renter makes a transaction.
3. The renter submits the rent request and proof of transaction to the admin.
4. The admin checks the validity and approves the rent request.
5. The renter receives a payment confirmation.

**Alternative Scenario:** Payment fails due to any system error.

**Alternative Flow:**
1. The renter attempts to make a payment.
2. The system fails to process the payment and displays an error message.


## Use Case ID: RH_003
**Use case name:** Submitting A Maintenance Request  
**Actor:** Renter  
**Main Scenario:** The renter submits a maintenance request.

**Basic Flow:**
1. The renter navigates to the maintenance request section.
2. The renter submits a maintenance issue.
3. The system sends the request to the admin.
4. The renter receives a confirmation that the request was submitted successfully.

**Alternative Scenario:** Maintenance request submission fails.

**Alternative Flow:**
1. The renter submits a maintenance request.
2. The system encounters an error due to missing information and displays a failure message.


## Use Case ID: RH_004
**Use case name:** View Rental Status  
**Actor:** Renter  
**Main Scenario:** The renter views their rental status in the system.

**Basic Flow:**
1. The renter navigates to the payment section.
2. The renter clicks on the rented room.
3. The system displays the current rental status, including rent due dates and payments made.

**Alternative Scenario:** The renter has no rent history.

**Alternative Flow:**
1. The renter navigates to the payment section.
2. The system displays the message, “User doesn’t have any rented rooms.”


## Use Case ID: RH_005
**Use case name:** All User Login  
**Actor:** Renter, Property Owner, Admin  
**Main Scenario:** Any user logs into the system.

**Basic Flow:**
1. The user navigates to the login section.
2. The user enters their login credentials (username and password).
3. The system verifies the credentials.
4. The user is successfully logged in.
5. The user is redirected to the home page.

**Alternative Scenario:** Login failed due to incorrect credentials.

**Alternative Flow:**
1. The user opens the system and enters incorrect login credentials.
2. The system displays a message indicating the login failure.


## Use Case ID: RH_006
**Use case name:** View Dashboard of Rental Payment  
**Actor:** Property Owner  
**Main Scenario:** The property owner views a summary of rental payments.

**Basic Flow:**
1. The property owner navigates to the payment dashboard.
2. The system displays an overview of all payments.


## Use Case ID: RH_007
**Use case name:** Edit Room Detail  
**Actor:** Admin  
**Main Scenario:** The admin updates the details of available rooms.

**Basic Flow:**
1. The admin navigates to the room management section.
2. The admin selects a room to edit.
3. The admin updates room details such as the representative image, price, description, and availability.
4. The admin publishes the room.
5. The system saves the updated room details.

**Alternative Scenario:** Update fails due to incorrect or missing data.

**Alternative Flow:**
1. The admin edits room details.
2. The admin attempts to publish the room.
3. The system detects missing or incorrect data.
4. The system displays an error message, prompting the admin to fix the errors before submitting.


## Use Case ID: RH_008
**Use case name:** Approve and Reject Rent Request  
**Actor:** Admin  
**Main Scenario:** The admin approves or rejects a rent request.

**Basic Flow:**
1. The admin navigates to the rent request section.
2. The admin reviews a pending rent request.
3. The admin either approves or rejects the request.
4. The system updates the room status and informs the renter of the decision.


## Use Case ID: RH_009
**Use case name:** Receive Maintenance Request  
**Actor:** Admin  
**Main Scenario:** The admin receives and reviews maintenance requests submitted by renters.

**Basic Flow:**
1. The admin navigates to the maintenance request section.
2. The system displays the list of submitted maintenance requests.
3. The admin reviews the requests.
4. The admin notifies the property owner about the issue.
5. The property owner resolves the issue.
6. After the issue has been resolved, the admin notifies the renter who submitted the maintenance request.

**Alternative Scenario:** There is currently no new maintenance request.

**Alternative Flow:**
1. The admin checks the maintenance request section.
2. The system indicates that there are no pending maintenance requests.


## Use Case ID: RH_010
**Use case name:** Post Announcements  
**Actor:** Admin  
**Main Scenario:** The admin posts an announcement for all visiting users and renters to view.

**Basic Flow:**
1. The admin navigates to the announcements section.
2. The admin writes a new announcement.
3. The admin posts the announcement.

**Alternative Scenario:** Posting an announcement fails due to a system error.

**Alternative Flow:**
1. The admin attempts to post an announcement.
2. The system displays a message indicating that the announcement failed to be posted.