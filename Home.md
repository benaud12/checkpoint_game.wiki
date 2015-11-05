# Basic Rules

- Geolocation game where a host creates a new game by setting a number of checkpoints. Players are then invited to participate in a race to get to each checkpoint and 'check-in'. Winner being the first to check-in to all checkpoints.

- Potential additional features:
  - Team play
  - Tasks / challenges at each checkpoint

The game is built using [Firebase](https://www.firebase.com). Apps are hosted as subdomains of `firebaseapp.com`, the control dashboard is available at `firebaseio.com`.

## Links

### Waffle board

https://waffle.io/Benaud12/checkpoint_game

### Original Firebase test (obsolete)

Web app page: https://resplendent-torch-5391.firebaseapp.com/

https://github.com/Benaud12/firebase_testing

### Test app

Dashboard page: https://test-checkpoint-game.firebaseio.com/

https://github.com/Benaud12/checkpoint_game/

### Live app

Dashboard page: https://checkpoint-game.firebaseio.com/

Web app page: https://checkpoint-game.firebaseapp.com/

### Start Chrome in a mode allowing location access from locally-served files

```
open -a "Google Chrome" --args --allow-file-access-from-files
```