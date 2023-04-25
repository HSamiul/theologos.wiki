Our project consists of four apps, each of which has their own primary responsibilities. We use apps to organize our code, though some apps depend on others.

Here is a breakdown of the different folders in the root directory of the project:
* `accounts` - app responsible for authentication and authorization of users (contains the User model, which inherits from Django’s built in User model)
* `bible` - app responsible for storing the Bible data and displaying the Bible and commentary split view
* `commentary` - app responsible for posts, comments, and votes 
* `data` - contains data on the Bible books, chapters, and verses in csv format
* `parser` - contains a Python script that parses the Bible csv data into a format compatible with the database (called a Django fixture)
* `profiles` - app responsible for user information that is not authentication-related (such as faith tradition)
* `static` - contains additional CSS styling on top of Bootstrap
* `templates` - contains HTML code reused throughout the project
* `theologos` - contains configuration files for the project

The architectural diagram below illustrates the apps and models and the relationships between them.

![Architectural Diagram of Apps and Models](https://user-images.githubusercontent.com/67844715/234405456-14f69f28-c8e4-4786-b45c-be357205e81d.png)