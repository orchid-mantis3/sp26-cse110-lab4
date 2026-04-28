1. 3 because since its using var for the variable, then its value is able to change throughout the loop(prices.length) which is gonna run 3 times, thus outputting i=3
2.  ReferenceError because discountedPrice only exists within the scope of the function discountedPrices's loop and not globally in the function like what the code's trying to do.
3.  150 because since finalPrince is declared and in scope for use, it'll output the calculated cost from the loop.
4.  [50, 100, 150] because "return discounted" will return the discounted array which filled with each discounted.push done in the loop where each input is multiplied by 0.5 to get the discounted prices and discounted is fully in scope to use.
5.  ReferenceError because i is declared using "let" meaning it only exists within the scope of the loop so it won't be defined outside of it.
6.  ReferenceError because discountedPrice is declared using "let" meaning it only exists within the scope of the loop so it won't be defined outside of it.
7.  150 because even though finalPrice is declared with let, it is within the scope of the whole function, and thus can be accessed
8. [50, 100, 150] since all the variables were accessible within the function to properly calculate the values.
9. ReferenceError because i is only declared with let inside the loop and thus doesn't exist outside of it.
10. 3 because length is declared within the whole function with const.
11. [50, 100, 150] since all variable are declared and accessed correctly so the loop can run properly and push the necessary values.
12. a: student['name']
    b: student['Grad Year']
    c: student['greeting']()
    d: student['Favorite teacher']['name']
    e: student['courseLoad'][0]
13. a: '32' because it detects that 3 is a string along with the + so it concatenates both into a string.
    b: 1 because "-" can never be seen as string concatenator so '3' will be seen as an int and substract 2 from it
    c: 3 because 3 + nothing(0) will still equal 3
    d: '3null' because the + with the '3' makes it think its a string concatenation
    e: 4 because true usually has a default value of 1 so that + 3 will equal 4
    f: 0 because false typically defaults to 0, null as well so it's 0
    g: '3undefined' because the '' and + makes its think its a string concatenation
    h: NaN because the - forces this to be an arithmetic operation so undefined becomes NaN and 3-NaN = NaN
14. a: true because the > and 1 forces this to be a arithmetic operation so 2>1
    b: false because since both are strings, they are compared lexographically which '2'>'1'
    c: true because == makes '2' into 2 and then proceeds normally
    d: false because === checks both value and type with no changing of types so 2 and '2' the string are not equal.
    e: false because true defaults to the value 1 which is not equal to 2
    f: true because Boolean(2) convert 2 to a boolean
15. == checks for equality but allows the changing of types but === is more strict, with no changes allowed
17. The result will be [2,4,6] because the function will take in the array and the loop will multiply each index by 2 and store them into the new array(newArr) and then return it, with doSomething being the callback to allow this to work.
19. The output of the above code is 1(from console.log line), then 2 and 3 are scheduled to be printed but 4 is printed first since its synchronous so then 3 and 2 are printed after.