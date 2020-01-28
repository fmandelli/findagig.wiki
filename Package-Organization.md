## Package and name convention
DDD approach to define packages and class names.

### Packages
#### gigfinder.subject-name
   *the current bounded context, a domain or sub-domain of the project*
- **api**  
   *the client interface, in this case, the Rest Controller*
- **application**  
   *A stateless orchestration layer. No business rules, define the transaction boundaries, eventually security aspects*

- **domain**  
  *Where business rules are implemented and the persisted entities that represent the domain model.*
  - **entity**    
    *JPA entities that represents domain entities*
  - **vo** (value objects)
  - **repository**

### Layers Communication Directions

On [his book](https://learning.oreilly.com/library/view/domain-driven-design-tackling/0321125215/), Eric Evans wrote:  
> Layers are meant to be loosely coupled, with design dependencies in only one direction. Upper layers can use or manipulate elements of lower ones straightforwardly by calling their public interfaces, holding references to them (at least temporarily), and generally using conventional means of interaction. But when an object of a lower level needs to communicate upward (beyond answering a direct query), we need another mechanism, drawing on architectural patterns for relating layers such as callbacks or OBSERVERS (Gamma et al. 1995).  
 

![dddlayers](https://www.citerus.se/wp-content/uploads/2009/09/dddlayers.png)


### References

*"THE BOOK" Domain-Driven Design: Tackling Complexity in the Heart of Software*  
- https://learning.oreilly.com/library/view/domain-driven-design-tackling/0321125215/

*Domain-Driven Design, short version book from InfoQ*  
- https://www.infoq.com/minibooks/domain-driven-design-quickly/

*Even shorter explanations of the layers and their possible components*  
- http://www.javajirawat.com/2013/05/ddd-application-file-structure.html
- http://static.olivergierke.de/lectures/ddd-and-spring

