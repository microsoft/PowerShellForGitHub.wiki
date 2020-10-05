<!-- Generated -->
# Get-GitHubCloneTraffic

## SYNOPSIS
Get the total number of clones and breakdown per day or week for the last 14 days for the
given GitHub Repository.

## SYNTAX

### Elements (Default)
```
Get-GitHubCloneTraffic [-OwnerName <String>] [-RepositoryName <String>] [-Per <String>] [-AccessToken <String>]
 [<CommonParameters>]
```

### Uri
```
Get-GitHubCloneTraffic -Uri <String> [-Per <String>] [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Get the total number of clones and breakdown per day or week for the last 14 days.
Timestamps are aligned to UTC midnight of the beginning of the day or week.
Week begins on Monday.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubCloneTraffic -OwnerName microsoft -RepositoryName PowerShellForGitHub
```

Get the total number of clones and breakdown per day or week for the last 14 days
from the microsoft\PowerShellForGitHub project.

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

### -Per
The interval at which return to return the view counts.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Day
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
## OUTPUTS

### GitHub.CloneTraffic
## NOTES

## RELATED LINKS

