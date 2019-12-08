Initially, we tried to find a Standard Object in Salesforce that we could use as our object for appointments. We tried to use the Event object, but found that we could not add any new Fields and Relationships to it. We also tried to use the Opportunity object, but found that we could not add new Master-Detail Relationships to it. After finding no other Standard Objects that appeared to have the outlines of what we would want in an Appointment object, we decided to create a custom object for appointments.

Similarly, we initially debated using different User permission sets to differentiate between Doctors and Customers. But after finding that we could not create Master-Detail Relationships with Users, we decided to create custom objects for the Doctors and Customers as well.


# Appointments
This object describes each appointment between a doctor and a customer.

fields:
* Start time
* End time
* Status (picklist)
* Description
* Doctor (Master-Detail relationship with Doctor)
* Customer (Master-Detail relationship with Customer)

# Customer

fields:
* First Name
* Middle Initial
* Last Name
* Full Name
* Full Address
* User (Lookup)
* City
* Country
* Street Address
* State
* Zip/Postal code
* Age
* Sex
* Notes

# Doctor

fields:
* Account (Lookup)
* Contact (Lookup)
* Doctor Name
* Email
* First Name
* Languages Spoken
* Last Name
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
* Number of Resident Doctors (Roll-up summary of Residence objects)

# Residence
Junction object created to allow one doctor to have offices in many locations.

fields:
* Doctor (Master-Detail relationship with Doctor)
* Office Location (Master-Detail relationship with Office Location)

