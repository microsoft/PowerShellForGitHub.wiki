<!-- Generated -->
# Get-GitHubAssignee

## SYNOPSIS
Lists the available assignees for issues in a repository.

## SYNTAX

### Elements (Default)
```
Get-GitHubAssignee [-OwnerName <String>] [-RepositoryName <String>] [-AccessToken <String>]
 [<CommonParameters>]
```

### Uri
```
Get-GitHubAssignee -Uri <String> [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Lists the available assignees for issues in a repository.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubAssigneeList -OwnerName microsoft -RepositoryName PowerShellForGitHub
```

Lists the available assignees for issues from the microsoft\PowerShellForGitHub project.

### EXAMPLE 2
```
$repo = Get-GitHubRepository -OwnerName microsoft -RepositoryName PowerShellForGitHub
$repo | Get-GitHubAssigneeList
```

Lists the available assignees for issues from the microsoft\PowerShellForGitHub project.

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
### GitHub.User
## OUTPUTS

### GitHub.User
## NOTES

## RELATED LINKS

