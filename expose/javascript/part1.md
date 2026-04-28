1. values added: 20
2. final result: 20
3. I shouldnt use var because the function scope makes var ignore any {} block like the if and else statements shown in the example which causes it to leak into the second console.log scope. It also may lead to vairable naming and debugging issues because of its scope.
4. values added: 20
5. ReferenceError: result is not defined because let makes result only exist within the scope of the curly braces of the if block not the whole function like var
6. TypeError: Assignment to constant variable or nothing, because since const makes it so it can't be reassigned, trying to code out result=num1+num2 throws this error, preventing line 9 from running
7. Nothing because of the error from trying to reassign result's value with the addition of the two parameters.
8. 