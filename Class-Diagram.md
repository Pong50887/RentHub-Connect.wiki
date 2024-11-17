# RentHub Connect Class Diagram

![RentHub-Class Diagram](https://github.com/user-attachments/assets/42709025-0722-4ce1-b328-6e82513cbaeb)

# Explanation
## Classes

``Rental``: Represents the rental agreements connecting rooms to renters.

``PropertyOwner``: Represents owner of the rental properties

``Renter``: Represents the users who rent rooms from the property owners

``Room``: Represents the available rental spaces within the property.

``RoomType``: Represents the type of the room property.

``Feature``: Represents features for roomtype.

``Announcement``: Represents announcements made by the admin to inform users of important updates.

``MaintenanceRequest``: Represents requests submitted by renters for maintenance issues.

``Transaction``: Represents financial transactions related to rent payments.

``RentalPayment``: Records renter payments, with fields for room, renter, amount, payment image, and status.

``Notification``: Alerts renters, with fields for recipient, title, message, post date, and read status.

``Status``: Enum with values ``approve``, ``reject``, and ``wait``.
