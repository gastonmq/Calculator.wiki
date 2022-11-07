Welcome to the Calculator wiki!

# UI:
Version:
* @angular-devkit/architect       0.1402.8
* @angular-devkit/build-angular   14.2.8
* @angular-devkit/core            14.2.8
* @angular-devkit/schematics      14.2.8
* @angular/cdk                    14.2.6
* @angular/cli                    14.2.8
* @angular/material               14.2.6
* @schematics/angular             14.2.8
* rxjs                            7.5.7
* typescript                      4.7.4

npm version: 14.15.5 (if have other version use nvm)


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

## Controller:
Why 4 Http Post? 
Although code is repeated, I think it is the cleanest way to separate basic operations from complex operations. Another reason is because having One Http Post request making a switch, else or having a type in the request will be a mess if you want to modify or add a new basic operation. 
If complex operations are needed it must be created in another controller


