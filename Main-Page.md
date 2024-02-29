# Section A: Description

**A.1)** State of System:
The system consists of several classes designed to manage an address book through a text-based user interface and everything seems to work fine.

**A.2)** List of Classes:
**1.**	AddressBook:
Manages a list of AddressEntry objects representing the address book. The AddressBook class uses an ArrayList to store AddressEntry objects which provides O(1) average case time complexity for addition and removal operations. In addition, it utilizes streams for filtering and sorting entries, which typically have O(n) time complexity. Lastly, loading entries from a file involves reading each line and splitting it into parts, resulting in linear time complexity O(n).
**2.**	AddressEntry:
Represents an entry in the address book which stores various details of an individual's address. The AddressEntry class uses instance variables to store address details. Getter and setter methods provide O(1) time complexity for accessing individual fields.
**3.**	Menu:
Provides a text-based user interface for managing the address book. The Menu class utilizes a Scanner for user input, which generally has O(1) time complexity for basic input operations. Menu options are implemented using a switch statement, which typically has O(1) time complexity for each case. In addition, operations like adding, removing, finding, and listing entries involve iterating through the list of entries which results in O(n) time complexity. Moreover, Loading entries from a file and removing entries based on last name involve reading each line or searching through the list of entries, resulting in linear time complexity O(n). 
4.	AddressBookApplication:
Initializes the Address Book Application, including the AddressBook and Menu, and starts the user interaction process. It primarily serves as an entry point for the application.

# Section B: [JavaDoc](https://hasibayoubi.github.io/Ayoubi_AddressBook/)

# Section C: UML/Design: contains the following
•	C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/131ea0d0-7c51-41d3-9c62-3799d1670d0c">

# Section D: Working Screenshots 
Screenshots showing your Java Application working (capture screen dumps into a Word document) for the following cases:
•	D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file.

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/f4fb6205-49ca-426a-b721-ed91ff465e52">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/861237f0-1fd3-4819-930b-b5b33ad40617">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/2e8a2f97-6cf3-42ed-8b98-1671fde90363">

•	**D.2)** Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing Show result of a new listing to standard output

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/4dd6afe7-48c3-4be7-a7e5-423cc50d3742">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/9f7dc3db-c8d6-4f4c-8df8-bcfd20a64bd2">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/64e889b4-3712-48e2-b1d4-472dee01a439">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/f407469f-df9a-47b4-8911-36ca60852cf9">

•	**D.3)** Work Instance 3: immediately following D.2 do a removal of an entry followed by a listing

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/a5dce2c4-880f-486d-b2b9-cce3eaafc6fc">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/4fcabf81-981c-45f2-a38c-33d231656849">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/ba834c17-748a-42bc-94f0-da723bbbd09a">

•	**D.4)** Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/c199eb72-e268-47db-bc30-8d08a323c6cc">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/47a32781-9b75-4042-bb58-611609d6c59f">

# Section E: Commit History: Screenshots showing the GitHub repository commits, show code tree

<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/edb85922-6135-4f9a-9b04-aa8dad2e5128">
<img width="2000" alt="image" src="https://github.com/hasibayoubi/Ayoubi_AddressBook/assets/82474817/41c9f3d1-317e-4f64-8c8b-325c75e84f49">


# Section F: Demonstrate Project: the link for YouTube demo [Project 1 Demo](https://youtu.be/ITuDH7fmxl4)


