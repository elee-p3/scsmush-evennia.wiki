# Disclaimer
For anybody outside of this random hobby project that stumbles upon this out of context: it is a fundamentally _amazing_ thing that a group of people build something that brings their community value and then go so far as to release it for free and with support for the rest of the world to use. We give a huge thanks and deep respect to those who have put their blood, sweat, and tears into Evennia.

But, you know, half the fun of being a software engineer / programmer / etc. is complaining about how other people do stuff in their software (even if you, yourself, have plenty of skeletons buried in your past work 🙄 😬 ), so...

# Background

## Single-Table Inheritance

Django allows [polymorphism](https://en.wikipedia.org/wiki/Polymorphism_(computer_science)) and [inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)) in models using an approach called "Single-Table Inheritance." This is a pretty gnarly way of doing things and is best avoided as it really complicates life, but as with all things overcomplicated and full of rough edges, it's what Evennia chose to leverage extensively. (If you're curious to read about some of the pitfalls of single-table inheritance, [here are some](https://docs.gitlab.com/ee/development/database/single_table_inheritance.html)).

STI operates by creating one, single table for an entire inheritance tree of models. The table has columns for the UNION of ALL fields in ALL the models in the inheritance tree, as well as an extra column that tells you what sub-type a given row is.

As with all things in Django and its spiritual siblings (e.g., Ruby on Rails, Laravel, etc.), STI is completely magicked away under the hood. To use it in Django, you simply enact "normal" Python3+ class inheritance. Some caveats apply. See below.

### STI Example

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
* type: `VARCHAR(128)`  <--- 🤨 WTF IS THIS?! Django adds this extra column (and manages its value automatically)

So if you actually look at the database once all of your models are in use, one row will conceptually be a base `Person` and will only have the minimum columns filled in and the next row could be a `FacultyMember` with all of the `Person`, `Employee`, and `FacultyMember` fields filled in. The only thing that would tell them apart is that for one row, the `type` column would be set (automatically by Django) to the string `"Person"`, and for the other row, the string `"FacultyMember"`. Awesome, right?

It actually seems really cool at first. Django does ALL the magic for you, so everything works exactly as you'd hope. For instance, all of the querying methods built into Django models are automatically filtered correctly for the subclasses:

```python
# Returns all People rows/objects (including subclasses)
Person.objects.all()

# Returns only the subset of objects that are ACTUALLY FacultyMembers
FacultyMember.objects.all()
```

Similarly, model-to-model relationships will work as you'd want with subclasses. All in all, it's pretty well-implemented.

But no. It's frakkin terrible. THA WORST. Don't do it in your own code!

### Code for STI in Django

There are a bunch of additional disclaimers I should be making here, but for simplicity's sake let's just say you can use STI in Django by creating new models and using normal Python inheritance to inherit from your existing models. For instance, in the example above, we could have:

```python
from django.db.models.base import Model

class Person(Model): # <-- inherits from Django base Model class
  # stuff goes here

class Employee(Person): # <-- inherits from Person model
  # other stuff

class FacultyMember(Employee): # <-- inherits from Employee model
  # yet more stuff

#... and so on
```

Note that when generating migrations, no migrations (nor associated tables) will be generated for "abstract" classes. (Note that Python doesn't have a _native_ notion of "abstract" classes [but Django does](https://docs.djangoproject.com/en/4.2/ref/models/options/#abstract).) This is why some of the classes in the Evennia typeclass hierarchy don't show up at the database level. For instance, `SharedMemoryModel` and `TypedObject` are abstract classes:

```python
class SharedMemoryModel(Model, metaclass=SharedMemoryModelBase):
    """
    Base class for idmapped objects. Inherit from `this`.
    """

    objects = SharedMemoryManager()

    class Meta(object):
        abstract = True

    ...
```

### Inheritance and the Evennia Typeclass hierarchy

> "What is a Typeclass?" Oh boy, that's a whole 'nother topic for another day. TL;DR: just think of it as a subclass of Django `Model` with some extra scaffolding for Evennia stuff. If you're working with core in-game objects like rooms, characters, etc., you're working with Typeclasses. See [their docs](https://www.evennia.com/docs/0.9.5/Typeclasses.html?highlight=typeclasses) for more.

In Evennia, there are a few main classes, but ***all "things"/entities are subclasses from a base model called `ObjectDb`.***

But wait, there's more.

Evennia has an extremely DEEP inheritance hierarchy. If you know anything about inheritance, you know that it is a) best avoided, and b) if you need to use it and it really is the best tool for the job (which it usually isn't), you should intentionally make your inheritance hierarchies as shallow as possible. So what did Evennia do?

```
     django.db.models.base.Model
         |
     SharedMemoryModel <--- abstract so it doesn't have a database table
         |
     TypedObject  <---- abstract so it doesn't have a database table
         |
     ObjectDb  <---- zzissss guy creates the database table (objects_objectdb)
         |
     DefaultObject
         |
     DefaultCharacter
         |
     Character
```

Shit like ☝️ that. The full tree is HUGE. Plz hold....[here you go](https://www.evennia.com/docs/0.9.5/Typeclasses.html#typeclasses).

So yeah...good luck. If you want to know what anything does, you need to read through 7 different classes and mentally compose the whole thing and your brain. Yay!

## Apps in Django

Apps are the core unit of module/bundling in Django. The idea is that all the models, views, controllers, etc. for one unit of functionality are all separable and independently distributable in distinct apps. See [the starting tutorial](https://docs.djangoproject.com/en/4.2/intro/tutorial01/#creating-the-polls-app) for more info.

This is an important concept and distinction because:

1. Migrations are generated on a per-app basis for the models in each app. It is VERY important that you always `evennia makemigrations` while specifying a specific app so that you don't inadvertently make migrations for Evennia itself. Baaaaad.
2. When making references to models, urls, etc. between apps/modules, you'll need to reference the other app by name to access the goodies inside (i.e., as opposed to the python package/path that you'd expect).

As a concrete example, when you want to create a relationship between models, you may need to provide a raw string (yep 😭 ) that specifies `<target_app_label>.<target_model_classname>`:

```python
# The character responsible for authoring this messageboard post.
author = models.ForeignKey(
    "objects.Character",
    blank=True,
    null=True,
    on_delete=models.SET_NULL,
)
```

In this case, the built-in Evennia model `Character` is in the `objects` app provided by Evennia.

This does not just apply to Evennia models. This is an aspect of Django, so it will ALSO apply when you are using one of _your own_ app's bits in a different one of your apps.

### Figuring out what app an Evennia model is in

Pretty tricky actually. Maybe there's an easier way, but what I figured out is that all Django model classes are automatically tagged with a hidden app label field. All you have to do is get your hands on the class and you an figure out what app its in. This can be done easily in `evennia shell`:

```python
>> from typeclasses.characters import Character
>> Character._meta.app_label
  => 'objects'
```
