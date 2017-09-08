```smalltalk
"Evaluate step by step and check alternate choices in several spots"
	projectName := 'Money'.
	safeProjectName := projectName copyWithout: Character space.
	destinationFolder := projectName "'Applescript St'".
	packagePrefix := "'ScrollableWorldMorph'."safeProjectName.
	
	source := MCDirectoryRepository allSubInstances detect: [ :e | e directory fullName includesSubstring: 'Shared'"safeProjectName" ].
	source := MCHttpRepository allSubInstances detect: [ :e | e location includesSubstring: "'Playground'"safeProjectName ].

	"Destination Repository"
	"Option 1: Create instance on local Git clone"
	"NB: Make sure local git clone is setup before proceeding!"
	destinationParent := FileLocator home / 'Dynabook' / 'Repositories'.
	destination := MCFileTreeRepository new
		directory: (destinationParent / destinationFolder / 'repository') ensureCreateDirectory;
		yourself.
	"Option 2: Instance already created
	destination := MCFileTreeRepository allSubInstances detect: [ :e | e location includesSubstring: projectName ]."
	
	files := source allVersionNames select: [ :e | e beginsWith: packagePrefix", '-'" ].
	"files := files reject: [ :e | (e copyAfterLast: $.) asNumber <= 70 ]."
	m := McProjectMigrate new
		source: source;
		versionFilenames: files;
		destination: destination.
	m executeGit
```