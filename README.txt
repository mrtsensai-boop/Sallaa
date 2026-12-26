15 characters for Godot 4. Animations in every GLB: idle, walk, run, jump, slide.

Loop idle/walk/run: attach this script to the character's root node.

extends Node3D

func _ready():
    var player: AnimationPlayer = find_child("AnimationPlayer")
    for n in ["idle", "walk", "run"]:
        player.get_animation(n).loop_mode = Animation.LOOP_LINEAR
    player.play("idle")

jump and slide play once and stay in place; move the character from game code.
Known issue: the capes of 06 and 12 pass through the floor during slide.
