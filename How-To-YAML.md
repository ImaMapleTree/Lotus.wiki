YAML stands for "YAML Ain't Markup Language." It's a human-readable data serialization format that is commonly used in software development. Think of it as a way to organize and store data in a simple and easy-to-read format.

Imagine you have a bunch of information that you want to store, like a list of your favorite books. In YAML, you can represent this information in a structured way. Let's take a look at an example:

![image](https://github.com/ImaMapleTree/Lotus/assets/59880284/23f56a9c-15a4-4ca8-8e16-0b6c683953a0)

In this example, we have a list of books. Each book is represented by a set of key-value pairs. The keys ("title", "author", and "year") represent different properties or attributes of the book. The corresponding values ("The Great Gatsby", "F. Scott Fitzgerald", and "1925") provide the actual data.

Indentation is used to define the structure. The hyphen (-) denotes the start of a new item in the list. It is important to maintain proper indenting otherwise the structure may become invalid.

Now, let's get a little bit more complex. Let's say you wanted to represent an apartment with multiple rooms. Each room should have a size, a number of windows, and a number of doors. Let's see what how we could represent something like that in YAML:

![image](https://github.com/ImaMapleTree/Lotus/assets/59880284/05ef3f59-b9cf-4b5e-98a1-d4bf0f46450a)

In this example, our YAML starts off named "Apartment" which consists of two smaller pieces named "Bedroom" and "Kitchen". The smaller pieces are made up of even smaller key-value pairs, where each key represents a property of the person, like "Size", "Doors", and "Windows". The corresponding values provide the specific details for each property.

You might notice that the structure is similar to what we saw earlier with the list of books, but instead of using a hyphen, we use indentation and a colon (:) to separate the key and value.

In these structures, indentation is key to showing relationship. Notice that "Bedroom" and "Kitchen" are indented in one level further than "Apartment" this establishes the relationship, that both "Bedroom" and "Kitchen" are properties of "Apartment", or in other words- they "belong" to "Apartment". This same pattern can be further observed with the properties "Size", "Doors", and "Windows" all being one indent in further from their respective parents. Once again, this establishes the relationship that these are properties of the text directly above.

By mastering these structures, you can express and understand very complex relationships at a glance. YAML is used very heavily throughout the configuration of Project Lotus, so it is useful to get familiar with it as a data format.