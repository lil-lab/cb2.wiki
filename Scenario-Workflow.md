# CB2 Scenario Workflow & Documentation

- [CB2 Scenario Workflow \& Documentation](#cb2-scenario-workflow--documentation)
- [Introduction](#introduction)
- [Example Scenarios](#example-scenarios)
- [Loading a Scenario](#loading-a-scenario)
- [Creating a Scenario](#creating-a-scenario)
- [Modifying Scenarios (Scenario File Format)](#modifying-scenarios-scenario-file-format)
  - [Adding more moves](#adding-more-moves)
  - [Adding Instructions](#adding-instructions)
  - [Changing who’s turn it is](#changing-whos-turn-it-is)
  - [Editing the map](#editing-the-map)
  - [Removing Cards](#removing-cards)
  - [Defining Custom Goal Cards.](#defining-custom-goal-cards)
  - [Resizing the Map](#resizing-the-map)
- [Scenario Scripting](#scenario-scripting)

# Introduction

CB2 supports scenarios, which allow you to recreate a moment in time from a game. You can also craft custom scenarios by editing a scenario file. We also provide a map editor tool (documented below) to create custom maps. If you have a scenario file already, you can skip to the section “Loading a scenario”. If you just want to try an example scenario, you can get a scenario file from the “Example Scenarios” section.

# Example Scenarios

We provide some example scenarios to demonstrate the CB2 environment. You can find them [here](https://drive.google.com/drive/folders/1DI8k2j0bWWvPFlWU1r8yoZmj-Adk400a?usp=sharing). Each JSON file is a scenario you can upload and try following the instructions in this doc. These were made using the map editor, which is documented below.

# Loading a Scenario

* Go to the scenario lobby (just 1 browser window this time): <code>[cb2.ai/play?lobby_name=scenario-lobby](http://cb2.ai/play?lobby_name=scenario-lobby)</code> and hit “Join Game”.
* You should be immediately taken to an empty, foggy map as the follower. Hit escape. You should see “Upload Scenario State” as an option. Sometimes it doesn’t appear. If that happens, refresh the page and try again.


![alt_text](images/scenario-empty-room.png "Empty Scenario Room")


* Select the file you saved in the Creating a Scenario File. It should now load! If you didn’t send an instruction as leader previously, or you didn’t end your turn, the follower (you) will be unable to move. That can be fixed though….
* The Scenario file format makes use of [HECS hexagon coordinates](https://en.wikipedia.org/wiki/Hexagonal_Efficient_Coordinate_System). If this is confusing, try to think of it as [two interlaced square grids](https://upload.wikimedia.org/wikipedia/commons/6/62/Hex2RecASA.jpg). To figure out your current coordinates, as well as the coordinates in front and behind you, hit “P” to see the coordinate overlay (pictured below in the bottom right).


![alt_text](images/follower-pov.png "Follower POV")


# Creating a Scenario

In order to create a scenario, we start a random CB2 game and use the in-game UI to save a scenario state file.


* Open two browser windows in the open lobby: <code>[cb2.ai/play?lobby_name=open](http://cb2.ai/play?lobby_name=open)</code>
* Hit <code>Join Game</code> on each. Try not to wait too long in between, or someone else might join and get connected with one of your clients.
* In the leader window, send an instruction, then hit <code>End Turn</code>.


![alt_text](images/leader_end_turn_button.png "Leader End Turn Button")

* Hit Escape, then <code>Save Scenario State</code>.

![alt_text](images/save_scenario_state.png "Save Scenario State")


# Modifying Scenarios (Scenario File Format)

The scenario file format is a JSON file, with its schema defined by the [Scenario](https://github.com/lil-lab/cb2/tree/main/src/cb2game/server/messages/scenario.py#L18) dataclass.

## Adding more moves

Ctrl + F “turn_state” and change “moves_remaining” to desired number of moves.


## Adding Instructions

Ctrl + F “objectives” and add additional objectives. Recommend choosing a scenario which already has an objective in it (send an instruction when first creating your scenario!) so you have a template to copy.

“uuid” has no requirements, except that it must be a unique string among all the other instruction UUIDs. “completed” and “cancelled” should be false.


## Changing who’s turn it is

Change “turn” in “turn_state”. Values:

1 - means follower

2 - means leader


## Editing the map

This is best done using the map editor. You can install the repo at

[https://github.com/lil-lab/cb2](https://github.com/lil-lab/cb2)

And then follow the python setup instructions on the main page. There's some documentation in the README on CB2 scenarios and the map editor.

From the repository, with the virtual env enabled, run the map editor with:


```
python3 -m cb2game.server.map_tools.map_editor
```


(No further command line parameters, it’ll pop-up a GUI asking you for a scenario file, and on close it pops up another GUI to save the modified scenario).

The map editor is very new, so read this part carefully…


![alt_text](images/map_editor.png "Map Editor")


There is no undo button, so save frequently and create copies of your files. The red button clears everything and the green button saves. The other buttons are (right pane) cells to place or (bottom pane) cards to place. Hitting tab/escape or switching away also closes the window. But it’ll again pop up a UI asking where to save progress. If you don’t save, you lose your work.


## Removing Cards

Select 0 in the card editor pane to delete cards -- then click on cards you'd like to remove.

## Defining Custom Goal Cards.

New: In the card creation tool panel, there's a row with options "N" and "G".
This lets you select between normal and goal cards. If any cards on a map are
goal cards, then the scenario's normal set-making rules will be replaced with a
new set of rules: To simply select all goal cards (and no non-goal cards). This
will cause the score to increase, and then the scenario will wait for any
monitoring script to detect the score and load a new scenario.

Deleting a goal card is similar to deleting a normal card.

![alt_text](images/goal_cards.png "Goal card tool pane")

## Resizing the Map

To shrink the board, change “rows” and “cols” vals in the “map” section of the JSON file and then re-open the scenario in the map editor (this isn't supported in the GUI).


# Scenario Scripting

The API is defined in `src/cb2game/pyclient/game_endpoint.py` [here](https://github.com/lil-lab/cb2/tree/main/src/cb2game/pyclient/game_endpoint.py). In particular, take note of classes `GameEndpoint` and `Action`

If you are writing a script to control scenarios, I recommend you check out the scenario_monitor demo utility [here](https://github.com/lil-lab/cb2/tree/main/src/cb2game/pyclient/demos/scenario_monitor.py). Your code will likely be similar, in particular, the code to actually connect to a CB2 server:


```
def main(host, scenario_id="", render=False, lobby="scenario-lobby", scenario_file=""):
    logging.basicConfig(level=logging.INFO)
    logger.info(f"Connecting to {host} (render={render}) (scenario_id={scenario_id})")
    client = RemoteClient(host, render, lobby_name=lobby)
    connected, reason = client.Connect()
    assert connected, f"Unable to connect: {reason}"

    game, reason = client.AttachToScenario(
        scenario_id=scenario_id,
        timeout=timedelta(minutes=5),
    )

    # If scenario_file is specified, read the scenario from the file.
    scenario_data = ""
    if scenario_file:
        with open(scenario_file, "r") as f:
            scenario_data = f.read()

    assert game is not None, f"Unable to join game: {reason}"
    # See scenario_monitor.py for implementation of ScenarioMonitor
    monitor = ScenarioMonitor(
        game, pause_per_turn=(1 / REFRESH_RATE_HZ), scenario_data=scenario_data
    )
    monitor.run()
    monitor.join()
```


There’s also a special [load scenario Action](https://github.com/lil-lab/cb2/tree/main/src/cb2game/pyclient/game_endpoint.py#L144) to upload a scenario JSON file. Here’s how it’s used in scenario_monitor.py:

```
            if self.scenario_data:
                logger.info(f"Loading scenario...")
                self.game.step(Action.LoadScenario(self.scenario_data))
```