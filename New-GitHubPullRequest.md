<!-- Generated -->
# New-GitHubPullRequest

## SYNOPSIS
Create a new pull request in the specified repository.

## SYNTAX

### Elements_Title (Default)
```
New-GitHubPullRequest [-OwnerName <String>] [-RepositoryName <String>] -Title <String> [-Body <String>]
 -Head <String> -Base <String> [-HeadOwner <String>] [-MaintainerCanModify] [-Draft] [-AccessToken <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Elements_Issue
```
New-GitHubPullRequest [-OwnerName <String>] [-RepositoryName <String>] -Issue <Int64> -Head <String>
 -Base <String> [-HeadOwner <String>] [-MaintainerCanModify] [-Draft] [-AccessToken <String>] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### Uri_Issue
```
New-GitHubPullRequest -Uri <String> -Issue <Int64> -Head <String> -Base <String> [-HeadOwner <String>]
 [-MaintainerCanModify] [-Draft] [-AccessToken <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Uri_Title
```
New-GitHubPullRequest -Uri <String> -Title <String> [-Body <String>] -Head <String> -Base <String>
 [-HeadOwner <String>] [-MaintainerCanModify] [-Draft] [-AccessToken <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Opens a new pull request from the given branch into the given branch
in the specified repository.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
$prParams = @{
    OwnerName = 'Microsoft'
    Repository = 'PowerShellForGitHub'
    Title = 'Add simple file to root'
    Head = 'octocat:simple-file'
    Base = 'master'
    Body = "Adds a simple text file to the repository root.`n`nThis is an automated PR!"
    MaintainerCanModify = $true
}
$pr = New-GitHubPullRequest @prParams
```

### EXAMPLE 2
```
New-GitHubPullRequest -Uri 'https://github.com/PowerShell/PSScriptAnalyzer' -Title 'Add test' -Head simple-test -HeadOwner octocat -Base development -Draft -MaintainerCanModify
```

### EXAMPLE 3
```
New-GitHubPullRequest -Uri 'https://github.com/PowerShell/PSScriptAnalyzer' -Issue 642 -Head simple-test -HeadOwner octocat -Base development -Draft
```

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

### -Base
The name of the target branch of the pull request
(where the changes in the head will be merged to).

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Body
The text description of the pull request.

```yaml
Type: System.String
Parameter Sets: Elements_Title, Uri_Title
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Draft
If set, opens the pull request as a draft.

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

### -Head
The name of the head branch (the branch containing the changes to be merged).

May also include the name of the owner fork, in the form "${fork}:${branch}".

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -HeadOwner
The name of fork that the change is coming from.

Used as the prefix of $Head parameter in the form "${HeadOwner}:${Head}".

If unspecified, the unprefixed branch name is used,
creating a pull request from the $OwnerName fork of the repository.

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

### -Issue
The GitHub issue number to open the pull request to address.

```yaml
Type: System.Int64
Parameter Sets: Elements_Issue, Uri_Issue
Aliases: IssueNumber

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaintainerCanModify
If set, allows repository maintainers to commit changes to the
head branch of this pull request.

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

### -OwnerName
Owner of the repository.
If not supplied here, the DefaultOwnerName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: Elements_Title, Elements_Issue
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RepositoryName
Name of the repository.
If not supplied here, the DefaultRepositoryName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: Elements_Title, Elements_Issue
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Title
The title of the pull request to be created.

```yaml
Type: System.String
Parameter Sets: Elements_Title, Uri_Title
Aliases:

Required: True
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
Parameter Sets: Uri_Issue, Uri_Title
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

### GitHub.PullRequest
## NOTES

## RELATED LINKS

