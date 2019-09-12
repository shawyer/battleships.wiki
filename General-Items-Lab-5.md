# Meeting Minutes 2
**Date/Location: 04-09-2019, EN310**

**Attendees: Daniel Shawyer, Indra Kusuma, Kimhong Lay**

**Start Time: 8.30**

**End Time: 9.30**

**Decisions**
* decision on the tool to use for code conversion
* decision on the coding standard
* **Kimhong** will add tutor account to the team tools (D1)
* **Daniel and Indra** will convert the VB code and fix the compile errors with the C# code (D2)
* Each member will complete the missing document (D3)
* **Indra** is responsible for validating the converted C# code (D4)

**Actions**
* **(R1)** The conversion of the code from VB to C# will be done on Telerik, which offers the online code conversion tool which was easy to use from the code conversion.

* **(R2)** The coding standard that we used for the C# project will be as below:
  * PacalCasing for classes, methods, interface and library
  * amelCasing for method arguments, variables


**Missing documentation:**
  * GameController.cs -> PlayHitSequence() function
  * GameController.cs -> PlayMissSequence() function
  * GameResources.cs -> LoadFonts() function
  * GameResources.cs -> LoadImages() function
  * GameResources.cs -> LoadSounds() function
  * GameResources.cs -> LoadMusic() function
  * GameResources.cs -> ShowLoadingScreen() function
  * GameResources.cs -> PlaySwinGameIntro() function
  * GameResources.cs -> EndLoadingScreen() function
  * GameResources.cs -> ShowMessage() function
  * GameResources.cs -> NewFont() function
  * GameResources.cs -> NewImage() function
  * GameResources.cs -> NewTransparentColorImage() function
  * GameResources.cs -> NewTransparentColourImage() function
  * GameResources.cs -> NewSound() function
  * GameResources.cs -> NewMusic() function
  * GameResources.cs -> FreeFonts() function
  * GameResources.cs -> FreeImages() function
  * GameResources.cs -> FreeSounds() function
  * GameResources.cs -> FreeMusic() function
  * GameResources.cs -> FreeResources() function
  * UtilityFunctions.cs -> AddExplosion() function
  * UtilityFunctions.cs -> AddSplash() function
  * UtilityFunctions.cs -> AddAnimation() function
  * UtilityFunctions.cs -> UpdateAnimations() function
  * UtilityFunctions.cs -> DrawAnimations() function
  * UtilityFunctions.cs -> DrawAnimationSequence() function
  * UtilityFunctions.cs -> UpdateAnimations() function
  * Model/AIHardPlayer.cs -> Target() function
  * Model/Player.cs -> IsDestroyed() getter
  * Model/Player.cs -> Hits() getter
  * Model/Player.cs -> RandomizeDeployment() function
  * Model/Player.cs -> Player() constructor
  * Model/SeaGrid.cs -> Height() getter
  * Model/SeaGrid.cs -> ShipsKilled() getter
  * Model/SeaGrid.cs -> DummyClass() function
  * Model/Ship.cs -> Column() getter
  * Model/Ship.cs -> Direction() getter
  * Model/Ship.cs -> Ship() constructor
  * Model/Ship.cs -> Hit() function
  * Model/Ship.cs -> IsDestroyed() getter
  * Model/ShipName.cs -> None enum var
  * Model/ShipName.cs -> Tug enum var
  * Model/ShipName.cs -> Submarine enum var
  * Model/ShipName.cs -> Destroyer enum var
  * Model/ShipName.cs -> Battleship enum var
  * Model/ShipName.cs -> AircraftCarrier enum var

# Functionality comparison (Validation)
Before
- The play button works when it's clicked, it does what it needs to do which is play the game

After
- When it's clicked, the play button gone missing and a couple of ships are also gone.

The functionality of the battleship game has somehow changes, the play button now cause more bugs. While previous version allowed us to play the game when we clicked it, but now once we clicked play button, the play button is missing and a couple of ships are gone.




