***
## Project Configuration (already configured)

.meta files must be visible to avoid broken object references:\
`Project Settings > Version Control > Mode: “Visible Meta Files”`

Plain text serialization must be active to avoid unresolvable merge conflicts:\
`Project Settings > Asset Serialization > Mode: “Force Text”`

Git does not understand the semantics of scenes and prefab files, therefore it must be configured to not automatically merge these files and treat them like binary files in the .gitattributes file:

    *.unity binary
    *.prefab binary
    *.asset binary

## Local Configuration (manual config for each installation of Unity)

In the file `.git/config` it can (optionally, recommended) be configured that the merge tool does not store backup files because there can be many of them:

    [mergetool]
	    keepBackup = false

For being able to merge with git from the commandline the unity merge tool needs to be defined in the `.git/config` file:

    [mergetool "unityyamlmerge"]
	    trustExitCode = false
	    cmd = "C:\<path-to-unity-install-folder>\Editor\Data\Tools\UnityYAMLMerge.exe" merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"

## Handling a merge conflict

***
