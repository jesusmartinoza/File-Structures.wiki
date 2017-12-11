Today's operating systems allow users to organize and store files easily and easily, as do database managers. However, all this abstraction implies a great deal of work since efficiency, performance and space must be taken into account, especially when the data are numerous and resources are limited.

This brief guide will explain how the organization of archives works from an engineering perspective, as well as create a tool to manipulate the basic procedures of the organization using a data dictionary that allows to add entities, attributes, organize sequentially, indexed and using b+ trees.

# Overall structure
Excluding the Forms classes the project is composed of the following classes.
* **File.cs**. It is the core part of the project, contains methods for writing and reading the file, as well as reserving space for the indexed sequential organization and allowing manipulation of the file header.

* **Attribute.cs**. Class to represent an attribute with its respective properties.

* **Entity.cs**. Class to represent an entity with its respective attributes and methods for printing and comparing.

* **Entry.cs**. It represents a record in the program.

If we take an MVC architecture pattern as a reference, the previous classes serve as the program model and the Form classes as the controller since they contain all the logic according to the user's actions.
