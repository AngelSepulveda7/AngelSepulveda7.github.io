# Computer Science ePortfolio

## About Me

I am a Computer Science student at Southern New Hampshire University, interested in mobile application development and UI/UX design.

## CS 499 Capstone Project

For my capstone project, I will be enhancing an Android Inventory Management Application originally developed in CS 360: Mobile Architecture and Programming.

My enhancements will focus on three areas:

- Software Engineering and Design
- Algorithms and Data Structures
- Databases

## Portfolio

My original and enhanced projects, code review, and supporting documentation will be added throughout CS 499.

## Code Review

### CS 499 Milestone One: Inventory Management Application

As part of my CS 499 Computer Science Capstone at Southern
New Hampshire University, I conducted a code review of an
Inventory Management Application that I originally developed
in CS 360: Mobile Architecture and Programming.

The code review examines the application's existing
functionality, identifies areas for improvement, and explains
the enhancements planned for three computer science categories:

- **Software Design and Engineering:** Improving application
  functionality, input validation, and user interface design.

- **Algorithms and Data Structures:** Implementing inventory
  searching, sorting, and expiration-date calculations.

- **Databases:** Improving database functionality, data
  integrity, and security.

The review also discusses how these improvements relate to
the CS 499 course outcomes and demonstrate my growth as a
computer science student.

### Watch My Code Review

[CS 499 Code Review on YouTube](https://youtu.be/RJnQK0c3Vug)


---

## Enhancement One: Software Design and Engineering

This section showcases the first stage of enhancements made
to my Inventory Management Application as part of the CS 499
Computer Science Capstone.

### Original and Enhancement One Artifacts

- [Download Original Inventory Application](./AngelSepulveda%20InventoryApp%20Original.zip)
- [Download Enhancement One Inventory Application](./AngelSepulveda%20InventoryApp%20Enhancement%20One.zip)

### Enhancement One Improvements

- Added optional expiration-date tracking.
- Implemented a calendar date picker.
- Improved record identification using unique database IDs.
- Improved input validation for item names and quantities.
- Updated the inventory interface to display expiration dates.
- Implemented database migration to preserve existing inventory data.

### Enhancement One Narrative

#### Artifact Description

The artifact I chose to enhance for this assignment is an Inventory Management Application that I originally developed in CS 360: Mobile Architecture and Programming at Southern New Hampshire University. I developed the application using Android Studio, Java, Kotlin, and SQLite. Its original purpose was to allow users to manage their inventory by creating an account, logging in, adding items, updating item quantities, and deleting items. The application also included an SMS alert feature for items whose quantities reached zero.

I chose this artifact because it directly relates to my career goal of becoming a mobile application developer. Additionally, it allowed me to revisit a previous project and improve it using the knowledge and skills I have gained throughout the computer science program.

#### Justification

I selected this artifact for inclusion in my ePortfolio because it demonstrates my ability to develop an Android application that integrates a user interface, application functionality, and database management. Although the original application provided basic inventory management features, there were several areas where its functionality and design could be improved.

One of the main features I enhanced was expiration-date tracking. Before the enhancement, users could only add an item's name and quantity. I modified the InventoryItem data class and SQLite database to include an optional expiration-date field, allowing users to specify an expiration date for each inventory item. I also added a calendar date picker to the Add Item and Edit Item dialogs to make selecting expiration dates easier. The application stores expiration dates in YYYY-MM-DD format in SQLite while displaying them in MM/DD/YYYY format to make them easier for users to read.

Another improvement involved changing how inventory records are edited and deleted. In the original application, inventory items were identified using their names, which could cause problems when multiple items had identical names. I modified these operations to use each item's unique database ID instead. This helps ensure that changes are applied to the correct inventory record.

I also improved input validation to prevent users from saving items with empty names, invalid quantities, or negative quantities. Additionally, I updated the inventory screen to display expiration dates alongside item names and quantities. These improvements make the application more reliable and improve the overall user experience.

#### Course Outcomes

This enhancement demonstrates my ability to design and evaluate computing solutions using computer science principles and software engineering practices. Updating the database schema, improving record identification, and validating user input required me to consider how different components of the application interact with each other. I also needed to account for existing inventory data when modifying the database. Instead of deleting the existing tables during the database upgrade, I implemented a migration that added the expiration-date column without losing previously stored inventory information.

This project also demonstrates my ability to use appropriate computing techniques, skills, and tools to implement solutions that deliver value. I used Android Studio, Kotlin, SQLite, and Android's DatePickerDialog to introduce additional functionality into the existing application. These enhancements make the application more useful while preserving its original inventory management features.

Finally, improving input validation and using unique database IDs helped me consider data integrity and how software design decisions can prevent unintended modifications to stored information. These improvements contribute to the reliability of the application and demonstrate the importance of developing a security mindset. However, additional security improvements could still be implemented in the future.

#### Reflection

Working on this enhancement gave me a better understanding of the importance of considering the entire application when developing new features. Implementing expiration-date tracking required changes to the data model, database helper, inventory activity, adapter, and XML layout files. Through this process, I learned that changes in one component often require changes in other parts of the application to maintain compatibility and functionality.

One challenge I encountered was modifying the SQLite database to add the new expiration-date column without losing existing inventory data. I addressed this by increasing the database version and implementing an upgrade process that added the new column while preserving existing inventory records. Another challenge involved modifying the inventory interface to accommodate expiration dates without making the layout difficult to read. This required me to make adjustments to the XML layouts and test the changes using the Android emulator. I also encountered XML formatting errors during the build process, which I resolved by reviewing the error messages and correcting the affected files.

After completing the enhancements, I tested the application to confirm that users could add, edit, and delete inventory items, select and clear expiration dates, and retain their changes after restarting the application. These tests helped me verify that the new features worked correctly alongside the application's existing functionality.

Overall, this enhancement helped strengthen my skills in Android development, database integration, debugging, and user interface design. This experience also showed me the value of improving an existing application rather than continuously developing a new one from scratch. The skills I gained through this project will be useful as I continue working toward my career goal of becoming a mobile application developer.
