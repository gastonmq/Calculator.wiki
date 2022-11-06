Welcome to the Calculator wiki!

This application has been design by Strategy pattern:

## 1. Support the configuration of the result depends on the calculation and request of the client (For example, some types of clients should receive green font if the result is even, for odd - red).)

If you want to send a font color you can add a font string to ResponseOperation class and send it in the response of the controller.
If you want to add that logic to the front you can update the input in 'app.component.html'. Now is using a [ngStyle]="{'color': response.font}"> but is easy to update this Eg: [ngStyle]="{'color': response.font > 0 ? green : red}"> 

## (2.	Add additional operations.)

In case you want to add more operations you have to identify if is a basic operation or a complex operation, if it is a basic you can add to BasicOperationController and add an Implementation for it, in the other case you have to create a new controller and new implementations.

## (3.	Add additional arguments.)

You cant test the API with Postman and send more than two arguments. 

Scripts to test in Postman:
(Post)
https://localhost:7127/api/BasicOperations/Addition
https://localhost:7127/api/BasicOperations/Substraction
https://localhost:7127/api/BasicOperations/Multiplication
https://localhost:7127/api/BasicOperations/Division

Body:
{
    "ValuesBasicOperations":[12,4,3]
}

The frontend is developed to send two arguments.
