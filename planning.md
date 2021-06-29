side view bombing game

get the highest score before you die.

terrain will spawn randomly each time.

vars

var setUp

## **key codes:**

  const UP_KEY = 87;

  const DOWN_KEY = 83;

  const LEFT_KEY = 65;

  const RIGHT_KEY = 68;

  const SPACE_KEY = 32;

  var upPressed = false;

  var downPressed = false;

  var leftPressed = false;

  var rightPressed = false;

  var spacePressed = false;


### Player:

  playerXpos

  playerYpos

  PlayerXspeed 5

  PlayerYspeed 5

  CONST PLAYER_SIZE 20


### Enemies:

EnemyXpos

EnemyYpos

EnemyXspeed

CONST ENEMY_SIZE 10

### Bomb:

BombXpos = PlayerXpos / 2

BombYpos = PLayerYpos

BombYspeed 2

CONST BOMB_SIZE 5


### **Functions:**

function PlayerDead(){

}

function EnemyDead(){

}

function EnemySpawn(){

}


function bomb(){
}

function createTerrain(){
}
