### List Of All Actions
* ToolchainAction(separate thread) - May be used for starting other programs, executing shell command, files manipulating. All Editor actions must be called in main thread
* ToolchainWorldAction(main thread) - Mainly used for world interaction(spawning actors, testing, debugging) in Editor
* ToolchainEditorAction - May be used for level modifying(modifying levels before launch, basic setup for levels) or creating Blueprint classes or other assets in Editor
* ToolchainLevelAction - Only used for level modifying(modifying levels before launch, basic setup for levels). Always mark current level modified(IsLevelModified = true)