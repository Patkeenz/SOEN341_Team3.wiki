# System Architecture:

## Description:

The program’s system architectural pattern is Model-View-ViewModel (MVVM). This architectural pattern is based on the Model-View-Control (MVC) pattern used for Web applications. This system architecture serves the separation of the user interface (UI) from the business logic and the database. Figure 1 shows a simple representation of the MVVM pattern.

_Figure 1 - MVVM Pattern_

![image](https://user-images.githubusercontent.com/71846917/157995517-4f681ce0-7555-47dc-b4d5-b47b76821ca7.png)

As shown in Figure 1, the MVVM architectural pattern is composed of three components: 
* **Model**: Contains the domain-specific data that the program will be using.
* **ViewModel**: Handles the display logic of View, updates the Model based on the actions in the View, and acts as a data converter between the Model and the View. 
* **View**: The part of the program where the user interacts with. The view represents the state of the ViewModel.


***
## Architecture diagram:

Figure 2 shows the architecture diagram for the shopping website:

![image](https://user-images.githubusercontent.com/71846917/158911783-dd906f19-a46d-45f0-86ba-7f959520eba2.png)



***
## Resources:

1- “MVVM - Learning JavaScript Design Patterns [Book].” https://www.oreilly.com/library/view/learning-javascript-design/9781449334840/ch10s06.html (accessed Mar. 11, 2022).

2- “CodingWithMitch.com.” https://codingwithmitch.com/blog/getting-started-with-mvvm-android/ (accessed Mar. 11, 2022).

