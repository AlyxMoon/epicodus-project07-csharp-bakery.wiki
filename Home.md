# Epicodus Project 7 | C# Bakery

### Brief Write-Up

I started with an abstract class for all of the products so that they could all be a part of the same list. Most of the logic is wrapped in the Register class, which holds a list of items and computes the price + deal. 

The Program class ended up being a little messy as I added more options to handle user input. My primary focus was that instead of having to type what you wanted to do (as in, type out "danish" or something), I wanted to have something more like a menu. Then to handle the different "pages" that could be shown, I had a variable to track the current state. I tried to split functionality as best I could do avoid excessive conditional nesting.