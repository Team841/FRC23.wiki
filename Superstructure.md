# Superstructure

[ Insert Documentation Here]
## Sudo code
```java
enum ArmState{
    Home,
    Lowscore,
    Midscore,
    Highscore,
    Groundpickup,
    Substationpickup,
  }


enum IntakeState{
    Cone,
    Cube,
    Empty,
}

enum PieceToPickup{
    Cone,
    Cube, 
    None
}

switch ArmState:
    if home:
        Go to home postion
        Wait codriver command to go to other states
    if Lowscore:
        Go to Lowscore postion
        if IntakeState.Empty then go ArmState.Home
    if Midscore:
        Go to midscore position
        if IntakeState.Empty then go ArmState.Home
    if Highscore:
        Go to Highscore position
        If IntakeState.Empty then go ArmState.home
    if Groundpickup or Substationpickup:
        go to position
        if IntakeState.Empty:
            Switch PieceToPickup:
                if Cone:
                    Pickup Cone 
                if Cube:
                    Pickup Cube
                if None:
                    pass
        if IntakeState != Empty:
            Go home
```


