# Office Location (custom object)

fields:
* Street
* City
* State
* County
* Zip code
* Full Address
* Number of Resident Doctors

# Residence (custom object)
Junction object created to allow one doctor to have offices in many locations.

fields:
* Doctor (Master-Detail relationship with Doctor)
* Office Location (Master-Detail relationship with Office Location)

# Customer (custom object)

fields:
* First Name
* Middle Initial
* Last Name
* Full Name
* User (Lookup)
* City
* Country
* Street Address
* Zip/Postal code
* Age
* Sex
* Notes

