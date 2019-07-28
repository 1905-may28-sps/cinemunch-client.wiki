### Member Table
* Member ID - Auto Generated Key - Primary Key
* First Name - Not Null
* Last Name - Not Null
* DOB -Restricted to user 18 or older (Date) - Not Null
* Email - Null
* Username - Unique
* Password - Not Null

### Movie Table:
* Movie Id - Primary Key
* Movie Name - Not Null
* Ticket Price - Number(10,2) - Not Null
  
### Menu Table:
* Menu Id - Primary Key
* Name - Not Null
* Description - Not Null
* Meal Price - Number(10,2) - Not Null

### Seating Chart Table:
* Seat Id - Primary Key
* Showtime Id - Foreign Key

### ShowTime Table:
* ShowTimeId - Primary Key
* ShowDate - ToDate - Not Null
* Movie Id - Foreign Key

### Order Table:
* OrderId - Primary Key
* MemberId - Foreign key
* MovieId - Foreign Key
* SeatId -  Foreign Key
* MenuId - Foreign Key
