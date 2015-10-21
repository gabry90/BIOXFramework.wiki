_This guide is being reviewed and will be updated with examples of use as the framework is developed. So I invite you to keep you updated :P_

# Introducing the framework

BIOXFramework is a framework written in C # for Monogame (3.4 currently) designed to help game developers in the implementation of some fundamental functionality.

The structure of the framework is divided into projects (all in one solution) and each of these provides some public managers to manage and access to its functionality.

### _Guidelines on the functionality of the framework:_

## BIOXFramework.Input

This feature also provide classes and methods useful for the control and management of input systems.
Currently supported devices are: keyboard, mouse and gamepad. In the future we will extend this functionality for touch devices.

## BIOXFramework.Audio

This feature also provide classes and methods useful for the control and management of audio and sound effects.
Currently they supported both audio and sound effects 2d / 3d

## BIOXFramework.GUI

This feature provides classes and methods for the control and management of the user interface part (UI).
This feature is still under development but supports some controls. In the future we will add more UI components.

## BIOXFramework.Physics

This feature provides classes and methods for the control and management of the physics system.
In addition to classical physics system this feature also provides a system of collisions 2d and 3d. The 3d part will be developed in the future after finishing the physics system 2d.

## BIOXFramework.Scene

This feature provides classes and methods for the control and management of the scenes within our game.

## BIOXFramework.Settings

This feature provides classes and methods for loading and saving of local settings.
In the future we will add functionality related to encryption and decryption algorithms to ensure a minimum of protection to the game settings.

## BIOXFramework.Utility

This feature provides classes and methods useful to make some common tasks.
In this project there are extension method and helpers in order to simplify some tasks that normally commit programmers have to write every time.