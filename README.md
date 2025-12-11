# Invaders

A classic Space Invaders clone built in Rust, running directly in your terminal!

## For Business/Non-Technical People

### What is this?

This project is a terminal-based game that recreates the classic "Space Invaders" experience. It's a demonstration of how to build a simple, interactive application using the Rust programming language. The game runs entirely within the command line, using text characters to represent the player, invaders, and shots.

### Why is this cool?

*   **Retro Gaming:** It's a fun, nostalgic trip back to the early days of video games.
*   **Lightweight:** Because it runs in the terminal, it's extremely lightweight and can run on almost any computer.
*   **Educational:** It's a great example of how to use Rust for game development, and it showcases how to create an interactive experience without a complex graphical interface.

### Screenshot

Here's what the game looks like in action:

```
+   +   +   +   +   +   +   +   +   +
x   x   x   x   x   x   x   x   x   x
+   +   +   +   +   +   +   +   +   +
x   x   x   x   x   x   x   x   x   x
+   +   +   +   +   +   +   +   +   +
x   x   x   x   x   x   x   x   x   x
+   +   +   +   +   +   +   +   +   +
x   x   x   x   x   x   x   x   x   x
+   +   +   +   +   +   +   +   +   +

                        |
                        |
                        A
```

## For Technical People

### Getting Started

To get started, you'll need to have Rust installed on your system. You can find instructions on how to install Rust [here](https://www.rust-lang.org/tools/install).

Once you have Rust installed, you can clone the repository and run the game with the following commands:

```bash
git clone https://github.com/CleanCut/invaders.git
cd invaders
cargo run --release
```

### Controls

*   **Move Left:** `Left Arrow`
*   **Move Right:** `Right Arrow`
*   **Shoot:** `Space` or `Enter`
*   **Quit:** `Esc` or `q`

### Architecture

The game is built using a simple, modular architecture. Here's a quick overview of the main components:

*   **`main.rs`:** The entry point of the application. It contains the main game loop, handles user input, and manages the game state.
*   **`player.rs`:** Defines the player's behavior, including movement and shooting.
*   **`invaders.rs`:** Manages the army of invaders, including their movement and behavior.
*   **`shot.rs`:** Represents a shot fired by the player.
*   **`frame.rs`:** Handles the rendering of the game screen. It uses a double-buffering approach to minimize flickering.
*   **`render.rs`:**  Contains the logic for drawing the game frame to the terminal.

### Dependencies

This project uses the following dependencies:

*   **`crossterm`:** For terminal manipulation, including cursor movement, styling, and input handling.
*   **`rusty_audio`:** For playing sound effects.
*   **`rusty_time`:** For timing-related functionality.

## Contributing

Contributions are welcome! If you'd like to contribute, please fork the repository and open a pull request.

## License

This project is licensed under the MIT License. See the `LICENSE` file for more details.

## Acknowledgments

*   The sound effects used in this game are from [mixkit.co](https://mixkit.co/free-sound-effects/nature).
*   This project was inspired by the [CleanCut/invaders](https://github.com/CleanCut/invaders/tree/master/src) tutorial.
