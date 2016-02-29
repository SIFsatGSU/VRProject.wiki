This page will be used for documentation on the main menu and its integration.

The name of the scene used for the main menu is "OpeningScene" and the associated C# class is WeaponOpeningScene.cs. The functionality of this class can be split into two main parts. 

The first part, located in the Update() method, handles playing the correct audio file when the ray enters a certain button. For example, when the ray enters the "Active Scene" button, an audio clip will play a voice saying "Active Scene."

The other part of this class is taken care of in the Fire() method, which is called once one of the buttons is pressed. Similar code is used to determine if the ray hits the button, but in this method, the appropriate scene is loaded. If the user clicks on a location besides the two buttons, another audio clip will be played which resembles failure. 

Currently, both buttons will play "Start Game" when hovered over and will both enter the same scene. This will be updated in the next edit.
