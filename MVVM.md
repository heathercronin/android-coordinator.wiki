# Intro
This project is fairly simple however defined below are the principles of MVVM that are maintained here.

![MVVM-unidirectionalDataFlow](https://user-images.githubusercontent.com/76451746/131518990-8a80a295-531c-4db4-b881-cec0e4bd9f89.png)

# Views
- Should be *extremely* lightweight. Note in all the Fragments and Activities in this project are only about ~50 lines or less. 
- Even as an app grows to be more complex the views should not get much more complicated than defined here. 
- They should only trigger a data flow in the viewmodel and respond to subsequent events via `LiveData`. 

# ViewModels
- All the business logic for the view should reside here. 
- Navigation shouldn't directly take place here, so there should be a delegate reference to the coordinator here.
- Likely responsible for maintaining some sort of state; however any data generated should come from the model layer

# Models
- This is anything that provides data to the ViewModel.
- In this sample project it's a very light-weight repository using RxJava, however you could use any mechanism that makes sense to retrieve data from your sources.
