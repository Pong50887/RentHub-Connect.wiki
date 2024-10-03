# RentHub Class Diagram

![RentHub-Class Diagram drawio (1)](https://github.com/user-attachments/assets/4cad977c-8c27-42fe-addc-9a91f10b351e)

# Explanation
## Classes
``User``: Represents users in the system.

``Announcement``: Represents notifications made by the admin to inform users of important updates.

``Admin``: Represents the admin responsible for managing operations and overseeing rentals.

``Room``: Represents the available rental spaces within the property.

``Rental``: Represents the rental agreements connecting rooms to renters.

``PropertyOwner``: 

``MaintenanceRequest``: Represents requests submitted by renters for maintenance issues.

``Renter``: 

``Transaction``: Represents financial transactions related to rent payments.


## Relationships
* Admin, Renter and PropertyOwner classes inherit User class.
* Admin look into Maintenance request, but Maintenance is not part of admin, so Admin class has Unidirectional association with MaintenanceRequest class.
* Admin creates announcement, so Announcement class cannot exist without Admin class(dependent), so Announcement class is a Composition of Admin class.
* Transactional request requires approval from admin, but is not a part of admin, so Admin class has Unidirectional association with Transaction class.
* Maintenance request only exist when a Renter submits one(dependent), so MaintenanceRequest class is a Composition of Renter class.
* Transaction only exists when Renter pays for their Rental(dependent), so Transaction class is a Composition of Renter class.
* Rental only exists when a Renter rents a room(dependent), so Rental class is a Composition of Renter class.
* Property Owner view rental status of a Room they own(dependent), so PropertyOwner class has Unidirectional association with Rental class.
* Rental requires a Room(dependent), so Rental is a Composition of Room.
* Property Owner owns a Room, and a room can only be enlisted on the web application if the owner contacted the admin(dependent), so Room is a Composition of PropertyOwner.