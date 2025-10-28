# Pong with C#

A simple Pong game from [Godot Assets](https://godotengine.org/asset-library/asset/535). The demo was used to run unit tests and Git practice for lab purposes.

Language: C#


## How does it work?

The walls, paddle, and ball are all
[`Area2D`](https://docs.godotengine.org/en/latest/classes/class_area2d.html)
nodes. When the ball touches the walls or the paddles,
they emit signals and modify the ball.

## Screenshots

![Screenshot](screenshots/pong.png)
