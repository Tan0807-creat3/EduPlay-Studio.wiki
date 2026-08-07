= Your First Project
:toc:
:toclevels: 2
:icons: font

This chapter walks you through creating your first EduPlay Studio project. By the end of this guide, you will have a simple project containing a scene, assets, and basic interactions.

== Before You Begin

Before creating your first project, ensure that:

* EduPlay Studio is installed correctly.
* The application launches without errors.
* You are familiar with the workspace.
* You have completed the link:First-Launch[First Launch] guide.

== Creating a New Project

To create a new project:

. Open EduPlay Studio.
. Select *New Project* from the Welcome screen or the *File* menu.
. Enter a project name.
. Choose a location to save the project.
. Select a project template or choose *Blank Project*.
. Click *Create*.

A new project will be generated automatically and opened in the editor.

TIP: Choose a descriptive project name to make it easier to identify later.

== Understanding the Project Structure

Each project contains its own workspace and resources.

A typical project structure looks like this:

[source,text]
----
My Project/
├── Assets/
├── Scenes/
├── Builds/
├── Project Settings/
└── Project File
----

Each folder serves a specific purpose:

[cols="1,3",options="header"]
|===
|Folder |Description

|Assets
|Stores images, audio, videos, fonts, and other resources.

|Scenes
|Contains all scenes used in the project.

|Builds
|Stores exported versions of the project.

|Project Settings
|Contains project-specific configuration.

|Project File
|The main file used to open the project.
|===

== Creating Your First Scene

A scene represents a single interactive page or activity.

To create one:

. Open the *Scenes* panel.
. Click *New Scene*.
. Enter a scene name.
. Confirm by clicking *Create*.

The new scene opens automatically in the Scene Editor.

== Adding Assets

Assets provide the visual and audio content for your project.

To import assets:

. Open the *Asset Library*.
. Click *Import*.
. Select one or more files.
. Click *Open*.

Imported assets become available throughout the project.

Supported asset types include:

* Images
* Audio
* Video
* Fonts
* JSON data
* CSV data

== Designing the Scene

With your assets imported, you can begin designing the scene.

Common tasks include:

* Adding images
* Creating text labels
* Inserting buttons
* Arranging objects
* Aligning elements
* Organizing layers

TIP: Use alignment tools to keep your interface clean and consistent.

== Adding Interactions

Interactive behavior is created using events and actions.

Examples include:

* Click a button
* Show or hide an object
* Play a sound
* Switch to another scene
* Increase a score
* Display a message

Even simple interactions can make educational activities much more engaging.

== Previewing Your Project

Before publishing, preview your project to verify that everything works as expected.

To preview:

. Click *Preview* on the toolbar.
. Test every interaction.
. Check text, images, and sounds.
. Close the preview when finished.

Repeat this process whenever significant changes are made.

== Saving Your Work

Save your project regularly to avoid losing progress.

You can save by:

* Clicking *Save* on the toolbar.
* Selecting *File → Save*.
* Pressing *Ctrl + S*.

If Auto Save is enabled, changes are saved automatically at regular intervals.

== Next Steps

Congratulations! You have created your first EduPlay Studio project.

Next, continue with link:Workspace-Overview[Workspace Overview] to learn more about the editor and its interface before exploring individual features in detail.