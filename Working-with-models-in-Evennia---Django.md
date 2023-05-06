This is a dumping ground, for now. Please add to it!

# Background

# Single-Table Inheritance

Django allows [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science)) and [inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)) in models using an approach called "Single-Table Inheritance." This is a pretty gnarly way of doing things and is best avoided as it really complicates life, but as with all things, it's what Evennia chose to use. (If you're curious about some of the pitfalls of single-table inheritance, [here's one](https://docs.gitlab.com/ee/development/database/single_table_inheritance.html)).

STI operates by creating one, single table for an entire inheritance tree of models. The table has columns for the UNION of ALL fields in ALL the models in the inheritance tree, as well as an extra column that tells you what sub-type a given row is.

Yeah, that made no sense. Here's a concrete example. Say you have the following abstract hierarchy of models you want to achieve:

```
       Person
      /       \
  Employee   Student
   /
FacultyMember
```

Pretty dumb, right? Yep. Sure is. Let's say that each has the following fields that need to be stored.

```
Person:
- name: string
- id: int
- birthdate: datetime
- deathdate: datetime

Employee:
- employee_num: int
- email: string
- title: string

FacultyMember:
- has_tenure: bool (but in practice just perma-set to false because FAKYUUUUUUU)

Student:
- student_num: int
- grade: int
```

Or whatever. This is a stupid made up example. It doesn't matter.

What STI does is create ONLY ONE DATABASE TABLE for ALL of those models. That one table will be the "persons_table" (or, you know, whatever, naming is hard) and it will have the following columns (e.g., using MySQL types):

* id: `INTEGER`
* name: `VARCHAR(128)`
* birthdate: `DATETIME`
* deathdate: `DATETIME`
* employeeNo: `INTEGER`
* email: `VARCHAR(256)`
* title: `VARCHAR(128)`
* has_tenure: `TINYINT` (no booleans in MySQL, just use 0 or 1)
* student_num: `INTEGER`
* grade: `INTEGER`
* type: `VARCHAR(128)`  <--- WTF IS THIS?!

So if you actually look at the database once all of your models are in use, one row will conceptually be a base `Person` and will only have the minimum columns filled in and the next row could be a `FacultyMember` with all of the `Person`, `Employe`, and `FacultyMember` fields filled in. The only thing that would tell them apart is the for one, `type` would be set to the string `"Person"` and for the other the string `"FacultyMember"`. Awesome, right?

No. It's frakkin terrible. THA WORST.

But wait, there's more.

Evennia has an extremely DEEP inheritance hierarchy. If you know anything about inheritance, you know that it is a) best avoided, and b) if you need to use it and it really is the best tool for the job (which it usually isn't), you should intentionally make your inheritance hierarchies as shallow as possible. So what did Evennia do?

```
     ObjectDb
         |
     DefaultObject
         |
     DefaultCharacter
         |
     Character
```

Shit like ☝️ that. The full tree is HUGE. Plz hold....[here you go](https://www.evennia.com/docs/0.9.5/Typeclasses.html#typeclasses).

So yeah...good luck.