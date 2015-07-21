# How to play

Start game from 'MainMenu' scene.

# Basic principles

'MainMenu' scene contains 'Characters' node. It will be transferred to the next scenes with all children. This node contains all characters (player and non-player).

Each character contains of multiple components. Component is responsible for the small piece of character data and abilities. Try to keep components as small as possible.

Each character may generate actions (short and phase) to interact with world and each other. These actions collected by special object called TimeMachine that executes these actions one by one.

# Action

Action is the smallest piece of player or non-player characters action. It may be eating, moving, relaxing and so on. Actions may be short or phase. Action should be derived from ShortAction or PhaseAction classes.

# TimeMachine

When player executes short action TimeMachine collects all available action producers, requests one short action from each character and executes them.

When player executes phase action TimeMachine collects all available action producers and executes short actions until nobody returns more short actions. Then TimeMachine requests one phase action from each action producer and executes it. And as the last step action producers notified about next phase start.

# Actions producer

Game has ShortActionsProducerComponent and PhaseActionsProducerComponent. These components store reference to the actual action producer (classes derived from ShortActionsProducer and PhaseActionsProducer).

Action producer is object that generates actions consumed by TimeMachine. Currently game has two phase and two short actions producers.

WalkerShortActionsProducer - this producer allows bot to walk across sublocations. It generates three walk actions and wait until next phase start.

WalkerPhaseActionsProducer - this producer generates sleep action on each phase.

PlayerShortActionsProducer - this action producer stores last player actions. The main difference from Walker that it does not really generate and decide anything. It is just storage for the player selected action.

PlayerPhaseActionsProducer - look at PlayerShortActionsProducer description.

# Editor

Editor folder contains Unity editor interface extensions.

CharacterLocationComponentEditor - character locations is not variable but property that allows to modify location of the player so Unity requires to create custom editor here to make sure that property state is correctly handled.

ShortActionsProducerComponentEditor and PhaseActionsProducerComponentEditor - allows to type safe modify actions producer in component with drag-and-drop. When you drop script object to the Unity editor field it has MonoScript type. MonoScript class has GetClass method to get underlying object type. It is checked and if object type is correct - MonoScript object stored to the component. Real type (actions provider) instantiated on component startup.