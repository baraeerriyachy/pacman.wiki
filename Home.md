Welcome to the pacman wiki!


@startuml Hachimi
title Hachimi — UML des classes

skinparam classAttributeIconSize 0
skinparam packageStyle rectangle
skinparam linetype ortho

package "fr.ul.acl.start" {
    class Main
}

package "fr.ul.acl.engine <<black box>>" {
    class GameEngineGraphical
    interface GamePainter
    interface GameController
    enum Cmd
}

package "fr.ul.acl.model" {
    class HachimiGame
    class HachimiPainter
    class HachimiController
    class Hero
    class Plateau
    class MapReader
    class MusicPlayer
    class OptionsMenu
    class WinScreen
}

' Entry point and engine
Main ..> GameEngineGraphical : creates / launches
Main ..> HachimiGame : creates
Main ..> HachimiPainter : creates
Main ..> HachimiController : creates

HachimiPainter ..|> GamePainter
HachimiController ..|> GameController

GameEngineGraphical ..> GamePainter
GameEngineGraphical ..> GameController
GameController ..> Cmd

' Game model
HachimiGame --> MapReader : loads map
MapReader --> Plateau : creates / configures
HachimiGame *-- Hero
HachimiGame *-- Plateau

' Options and sound
OptionsMenu ..> HachimiController : changes controls
OptionsMenu ..> MusicPlayer : changes sound settings
HachimiController --> MusicPlayer : uses

' End of game
GameEngineGraphical ..> WinScreen : displays after victory

@enduml
