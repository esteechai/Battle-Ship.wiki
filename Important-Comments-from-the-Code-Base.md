**MenuController.vb**

* DrawMainMenu()/DrawGameMenu()/DrawSettings() 
> 'Clear the screen to black 'SwinGame.DrawText
* DrawButtons() 
> 'SwinGame.FillRectangle

**UtilityFunctions.vb**

* DrawCustomField() 
> 'SwinGame.FillRectangle **Line 101** 

> 'If small Then fill color **Line 121** 

**GameController.vb**
* StartGame()
> 'AddHandler _human **Line 84**

* EndGame()
> 'RemoveHandler _human **Line 96**



