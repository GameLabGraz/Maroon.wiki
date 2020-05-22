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

## Local Configuration
 
    [mergetool "unityyamlmerge"]
    trustExitCode = false
    cmd = 'C:\Program Files\Unity\Editor\Data\Tools\UnityYAMLMerge.exe' merge -p "$BASE" "$REMOTE" "$LOCAL" "$MERGED"

## Handling a merge conflict

***
