<!-- Generated -->
# Set-GitHubLabel

## SYNOPSIS
Updates an existing label on a given GitHub repository.

## SYNTAX

### Elements (Default)
```
Set-GitHubLabel [-OwnerName <String>] [-RepositoryName <String>] -Label <String> [-NewName <String>]
 [-Color <String>] [-Description <String>] [-PassThru] [-AccessToken <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### Uri
```
Set-GitHubLabel -Uri <String> -Label <String> [-NewName <String>] [-Color <String>] [-Description <String>]
 [-PassThru] [-AccessToken <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Updates an existing label on a given GitHub repository.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Set-GitHubLabel  -OwnerName microsoft -RepositoryName PowerShellForGitHub -Label TestLabel -NewName NewTestLabel -Color BBBB00
```

Updates the existing label called TestLabel in the PowerShellForGitHub project to be called
'NewTestLabel' and be colored yellow.

## PARAMETERS

### -AccessToken
If provided, this will be used as the AccessToken for authentication with the
REST Api. 
Otherwise, will attempt to use the configured value or will run unauthenticated.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Color
Color (in HEX) for the new label.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: LabelColor

Required: False
Position: Named
Default value: EEEEEE
Accept pipeline input: False
Accept wildcard characters: False
```

### -Description
A short description of the label.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Label
Current name of the label to be updated.
Emoji and codes are supported.
For more information, see here: https://www.webpagefx.com/tools/emoji-cheat-sheet/

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: LabelName

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -NewName
New name for the label being updated.
Emoji and codes are supported.
For more information, see here: https://www.webpagefx.com/tools/emoji-cheat-sheet/

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: NewLabelName

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OwnerName
Owner of the repository.
If not supplied here, the DefaultOwnerName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: Elements
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the updated Label. 
By default, this cmdlet does not generate any output.
You can use "Set-GitHubConfiguration -DefaultPassThru" to control the default behavior
of this switch.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RepositoryName
Name of the repository.
If not supplied here, the DefaultRepositoryName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: Elements
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Uri
Uri for the repository.
The OwnerName and RepositoryName will be extracted from here instead of needing to provide
them individually.

```yaml
Type: System.String
Parameter Sets: Uri
Aliases: RepositoryUrl

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### GitHub.Branch
### GitHub.Content
### GitHub.Event
### GitHub.Issue
### GitHub.IssueComment
### GitHub.Label
### GitHub.Milestone
### GitHub.PullRequest
### GitHub.Project
### GitHub.ProjectCard
### GitHub.ProjectColumn
### GitHub.Reaction
### GitHub.Release
### GitHub.ReleaseAsset
### GitHub.Repository
## OUTPUTS

### GitHub.Label
## NOTES

## RELATED LINKS

