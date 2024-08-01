# Explanation of the subjects

##  1 Variables
Programming is the art of writing instructions to the computer such that it achieves your desired task.
Learning programming is a process of making mistakes and learning from them
Do NOT get discouraged when you can't solve a challenge.
A variable is used to store information so that you can use it and manipulate it later on.
let age = 21 creates an age variable that is 21.

instruction
The first programming concept you will learn about is variables.
We will have several lessons, challenges to explain what they are, why we need them, and how they work.

A variable is used to store information so that you can use it and manipulate it later on.

For example, let's say you want to ask the user for their age so that you can check if they are eligible for voting in their municipality.
You would need a variable for that.

Later on, you can perform checks on that variable and have different behaviors based on its value. For example, is the user over 18? Then they are allowed to vote. Otherwise, they are not allowed.

You can also manipulate it: You can show the user how old they will be in 10 years by adding 10 to that variable (not a super exciting example, but bear with us 😄).

Here's how you can define a variable (in JavaScript):

let age = 21
We will explain let and = in the next lesson, for now, let's focus on how age is 21.

In English, you would say: The age is 21.

If we break this down, there are 4 things happening here:

let
age
=
21
let is a keyword that we use to tell the computer that we want to create a new variable.
It is then followed by the name of the variable. In this example we chose age.
Then followed by the equal sign = which assigns it (or gives it a value)
21 is a number that we chose as the value of this [variable](https://learnprogramming.online/app.html#) .

## let is only for declaration

The first time you define a variable, you have to define it with let, however, the next time you use that variable, you should NOT use let anymore; here's an example:

``` javascript
let year = 2020
year = 2030
```

See how after you define the variable year with let, you can use it by writing its name: year.
You should NOT use let again, as let is only used once when declaring the variable.

Now let's see another example where we define two variables:

``` javascript 
let year = 2020
let next = year + 1
```

Notice how we defined a new variable called next, which is: ```year + 1.```

We only used let once per variable declaration. So the second line of code had a ```let``` because we are defining a new variable next.

Note that ```year + 1``` does NOT change the value of year, it simply performs an operation and can be seen as ```2020 + 1``` (because year has the value of 2020).

## Recap
Chapter recap
The first time you define a variable, you have to define it with let
The next time you use that variable, you should NOT use let any more. Just directly use the variable by its name.
variable + 3 performs an operation that adds 3 to the variable. It does NOT modify the variable.
Be careful of hardcoding. Do not replace variable + 3 with a number because we want our code to work for any value given to variable.
The + operator adds the 2 numbers on its left and right
The * operator multiplies the 2 numbers on its left and right

