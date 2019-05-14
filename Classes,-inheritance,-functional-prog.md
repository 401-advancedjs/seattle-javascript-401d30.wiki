# Contextual This
* refers to the parent

`$(#div).on('click, function() => {`
`console.log(this) //this === #div`
`});`

*Be careful with the scope of this

`$(#div).on('click', function() => {`

`$(#insideDiv).on('click', function() => {`

`console.log(this) //this === #insideDiv`

})`
`});`

# Functional Programming (FP)
* Helps create more functional programs with less code
* Allows us to chain methods
* * Ex: using forEach, map, reduce, filter, etc instead of for loops

# Inheritance
### Delegation / Differential Inheritance
* A prototype that serves as a base for another object
* Preserves memory because you only write it once but it can be used by all instances

### Concatenative Inheritance / Cloning / Mixing
* Copying properties from one object to another (without storing a reference)
* Stores default state of objects

### Functional Inheritance
* Uses factory functions but adds new properties to it (usually through concatenative inheritance)
* Using functions adds privacy to the data (hides sensitive information so that the user cant access it)