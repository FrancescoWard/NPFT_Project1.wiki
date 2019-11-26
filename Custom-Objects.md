# Customer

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

# Doctor

fields:
* Doctor Name
* Email
* Languages Spoken
* Phone Number
* Sex
* Specialty
* User (Lookup)


# Office Location

fields:
* Street
* City
* State
* County
* Zip code
* Full Address
* Number of Resident Doctors

# Residence
Junction object created to allow one doctor to have offices in many locations.

fields:
* Doctor (Master-Detail relationship with Doctor)
* Office Location (Master-Detail relationship with Office Location)

# Appointments
This object describes each appointment between a doctor and a customer

fields:
* Start time
* End time
* Status (picklist)
* Description
* Doctor name (Master-Detail relationship with Doctor)
* Customer name (Master-Detail relationship with Customer)

