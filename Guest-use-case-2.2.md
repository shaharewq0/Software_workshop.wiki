**Name**: register guest

**Actor**: User

**Pre-conditions**: The user has system role of guest

**Parameters**: i.d. , password

**Actions**:
* the system will check that a user with this i.d. is not registered
* delete old system role of the user
* give new system role of registered to the user
