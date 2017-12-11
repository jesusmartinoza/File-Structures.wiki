This organization contains records organized in the order in which they were entered. The order of the records is fixed. Records in sequential files can be read or written only sequentially. New records are added at the end of the file.

In this software, entities and attributes are sorted in this way because there are usually few records. 

## Entities
An entity is build as follows.
![](https://github.com/jesusmartinoza/File-Structures/blob/master/Wiki%20Assets/Entities.png?raw=true)

## Attributes
A new attribute consists of a name of 30 characters of 1 byte each, a type that says whether it is integer or 1-byte character, the length of the attribute, file address, type of index(PrimaryKey, ForeignKey, BPlusTree, Dynamic Hash), the address of index structure, and a pointer to the following attribute.
![](https://github.com/jesusmartinoza/File-Structures/blob/master/Wiki%20Assets/Attributes.png?raw=true)