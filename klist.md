[klist.h](https://github.com/KartikAiyer/cutils/blob/master/inc/cutils/klist.h) is a linked list implementation where the storage for the linked list element is provided by the entry that is being stored in the list. 

This is accomplished using the inheritance pattern available in C. Clients that want to store data in the linked list should represent that data as a `struct` whose first member is `KListElem` type.

Prepend and poping the first element off the list are O(1). The API is provided as a set of macros. This list pattern in used in some of the abstractions provided in this library. 
 