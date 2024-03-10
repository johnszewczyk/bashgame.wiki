# Display & Input
_Copy & paste code blocks are complete for easy pasting into your terminal_

The foundations of an electronic game are:

1. a thing to stare at (a display)
2. a way to interact (a controller)

<br>

## IN THIS GUIDE
* Draw a game screen.
* Create a controllable element.

<br>

## Display

**Draw a "screen" consisting of "pixels"**

🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>
🌲🌲🌲🌲🌲🌲🌲🌲🌲🌲<br>

**Use a loop to draw 100 pixels/ tiles with line breaks.**

```bash
#!/bin/bash

function drawScreen {
  # Function to draw display data to screen

  clear

  # line counter
  local -i line=0

  for _ in {1..100}; do
    ((line++))
    echo -n "🌲"

    #  new line & reset line counter
    [[ $line -eq 10 ]] && echo && line=0
  done
}
drawScreen
```

The function `drawScreen` uses a `for` loop to `echo` a character to the terminal line 100 times, creating a new line every 10 characters via the `$line`. This example only draws the screen once. A game updates and draws its display constantly to show motion. 

This is one of the simplest ways to draw a screen, but a method to draw elements at a given pixel address is needed. So, an indexed array can keep track of all pixels. This allows pixels to be managed and updated.

#### Make a Pixel Array

```bash
function makeGame {
  # Function to populate array used as "framebuffer" or display

  for ((i = 0; i < $((gamesize * gamesize)); i++)); do
    game_map+=("$TILE1")
  done

}
makeGame
```

<br>

## Input

Bash has a unique and exceptionally straightforward method to collect a user's keyboard input.

* The Bash `read` command prompts the user for keyboard input.

* `read -n1` receives only the first keypress, ideal for a single-key controller-type input.

* `read -n1 -t1` waits one second for input before moving to the next iteration, **creating a "live" game environment where time passes regardless of user input.**

### Example - Input

```bash
#!/bin/bash

function movePlayer() {
  # Function to translate keyboard into directional movement

  local -i x=0
  local -i y=0
  local -i time=0
  local keystroke

  while [[ $keystroke != q ]]; do

    clear
    ((time++))

    # info
    echo "Move with WSAD."
    echo "  x value: $x"
    echo "  y value: $y"
    echo "  t value: $time"

    # wait for any input key
    read -rsn1 -t1 keystroke

    [[ $keystroke == "w" ]] && ((y = y + 1)) # directional movement north
    [[ $keystroke == "a" ]] && ((x = x - 1)) # directional movement west
    [[ $keystroke == "s" ]] && ((y = y - 1)) # directional movement south
    [[ $keystroke == "d" ]] && ((x = x + 1)) # directional movement east

  done

}

movePlayer
```

The function `movePlayer` shows a simple way of polling keyboard input in a live environment on an (X,Y) coordinate plane.

<br>

# Final

```bash
#!/bin/bash
function init {
  declare -g keystroke=0
  declare -g -i p_index=$((gamesize * gamesize / 2))
  declare -g -i old_index=$p_index

  #  map vars
  declare -g -i gamesize=10
  declare -g -a game_map=()

  #  tile vars
  declare -g -r TILE1=🌲 # empty
  declare -g -r TILE2=🏃 # cursor

}

function drawScreen {
  # Function to draw display data to screen

  # line break var
  local -i line=0

  clear

  # draw array of screen
  for each in "${game_map[@]}"; do
    ((line++))
    echo -n "$each "

    [[ $line -ge "$gamesize" ]] && echo && line=0

  done

  # draw extra data
  echo
  echo "Player index: $p_index of ${#game_map[@]}"

}

function takeInput {
  # Function to poll for keyboar input

  # save old position
  declare -g old_index=$p_index

  local -i offset=0

  # hint
  echo
  echo "Use A S D W to move around. Q to quit."

  # take input
  read -rsn1 -t1 keystroke

  [[ $keystroke == "w" ]] && ((offset -= gamesize)) # directional movement north
  [[ $keystroke == "a" ]] && ((offset -= 1))        # directional movement west
  [[ $keystroke == "s" ]] && ((offset += gamesize)) # directional movement south
  [[ $keystroke == "d" ]] && ((offset += 1))        # directional movement east

  # keep in bounds
  [[ $p_index -gt $((gamesize * gamesize - 1)) ]] && offset=$((gamesize * gamesize))
  [[ $p_index -lt 0 ]] && offset=0

  # set new position
  ((p_index += offset))

}

function updateScreen {
  #  Function to update display data after movement

  # set old location
  game_map[old_index]=$TILE1

  # set new location
  game_map[p_index]=$TILE2

}

function makeGame {
  # Function to populate array used as "framebuffer" or display

  for ((i = 0; i < $((gamesize * gamesize)); i++)); do
    game_map+=("$TILE1")
  done

}

function startGame {
  # Function to run game main loop

  while ! [[ $keystroke == "q" ]]; do

    # write changes to display
    updateScreen

    # draw screen
    drawScreen

    # take input
    takeInput

  done

  # end game
  clear
  echo "GAME OVER"
  sleep 1
}

#  hide cursor
tput civis

# initialize
init

# make map
makeGame

# start main loop
startGame

# clean up
tput cnorm
```
#### End

This script creates a very simple text-based game in a terminal window. The game consists of a grid-like map where the player can move a cursor around using the WASD keys.

