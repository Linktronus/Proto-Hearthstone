# Proto-Hearthstone
Proto-Hearthstone is a 2D turn-based card battler game built with C++ and the SFML graphics library. This project was developed as an educational exercise in software architecture, with the purpose of exercising and applying the concepts Object-Oriented-Programming.

#### Demo video:
[![Proto-Hearthstone gameplay](https://img.youtube.com/vi/udOik_CNGbc/maxresdefault.jpg)](https://youtu.be/udOik_CNGbc)

# Gameplay features
- Different classes - the player can choose between different classes (currently Warlock and Hunter), each having a unique signature spell and a custom deck
- Dynamic board state - Interactive click-based GUI where players manage mana, play minions and cast spells. Includes dialog box for communicating with the player, stating errors and possible actions (also used for debugging)
- Resource management - Automated loading and caching of textures and fonts to enhance performance
- Robust game loop - Handles event polling, turn switching and collision detection for card selection
# Software architecture
## Design patterns
- Singleton 
    - Used for global engine managers like the `game` controller, `ResourceManager` and `CardFactory` to ensure centralized control and prevent resource duplication
    - Implemented through a template class in order to apply the pattern consistently across different managers
- Factory - Encapsulates card creation logic in the `CardFactory`, allowing the engine to easily instantiate minions and spells, as well as making it easier to add new ones
- Builder - Simplifies the initialization of `player` objects and allows for easy addition and modification of the different classes and their respective decks
- Polymorphism 
    - The `card` abstract base class defines virtual methods like `action()` (used for gameplay logic) and `draw()` (non-virtual interface used along with `draw_details()` for displaying objects on the GUI).
    - These are overriden by `minion` and `spell` classes to provide specific gameplay behaviors and interaction logic
## Technical Highlights
- Abstract interfaces - The `card` class acts as a pure virtual interface for all board entities. Everything else is built on top of it, the main game loop doesn't need to worry about it
- State management - Tracking turns, object selections and game messages through a centralized `game` controller
- STL containers - `std::unordered_map` is used for O(1) asset retrieval and `std::vector` is used for managing the many card pools in the game
- Exception handling: Custom exception logic via `GameMessage` and other derived classes is used to transmit gameplay feedback (like "Not enough mana" and "Wrong target! Expected enemy") from deep logic to the UI

# Tehnologies used
- C++ - Core programming language
- CMake - Cross-platform build system used to configure the project, manage dependencies and the compilation project
- SFML 3.0 - Simple and Fast Multimedia Library used for rendering, window management and input management
# How to download and run
- Look for the latest release 
- Download the .zip archive for your operating system
- Extract the contents and run the executable
