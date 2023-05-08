# General Requirements

* HIPAA compliant
* Cross-platform compatible 
* Catalogs and analyzes patient data
* Shouldn't include duplicates when migrating data into the app 

# User Groups

* Admins
* Board Certified Behavioral Analysts (BCBAs)
* Technicians
* Patients 

# Employee Requirements

Employees may be admins, case managers, or technicians, in decreasing order of privilege (POLP - principle of least privilege).

* Record patient data
* Create customized programs (plans) and reports
* Manage access to data
* Manage session reports
    * Includes: 
        * Each report involves a student and at least one employee.
        * Reports display session notes and graphs and of behaviors over sessions/specified time periods.
        * Includes the reporting data for the session.
        * Includes the structure of the report at the time the session was saved.
    * Actionable Items: 
        * Create new reports
        * View reports
        * CRUD (create, read, update, delete)
    * Is COPIED from the state of the student's program entry.
* Manage program reports
    * Contains behavior data.
    * These are COPIES of behavior templates, NOT foreign key references.
    * When a behavior is added to a program, the structure is duplicated over. 
    * Behavior templates describe the behavior including name, description, data type, and eventually completion criteria. 
