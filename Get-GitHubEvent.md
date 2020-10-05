<!-- Generated -->
# Get-GitHubEvent

## SYNOPSIS
Lists events for an issue, repository, or a single event.

## SYNTAX

### RepositoryElements (Default)
```
Get-GitHubEvent -OwnerName <String> -RepositoryName <String> [-AccessToken <String>] [<CommonParameters>]
```

### EventElements
```
Get-GitHubEvent -OwnerName <String> -RepositoryName <String> -EventId <Int64> [-AccessToken <String>]
 [<CommonParameters>]
```

### IssueElements
```
Get-GitHubEvent -OwnerName <String> -RepositoryName <String> -Issue <Int64> [-AccessToken <String>]
 [<CommonParameters>]
```

### EventUri
```
Get-GitHubEvent -Uri <String> -EventId <Int64> [-AccessToken <String>] [<CommonParameters>]
```

### IssueUri
```
Get-GitHubEvent -Uri <String> -Issue <Int64> [-AccessToken <String>] [<CommonParameters>]
```

### RepositoryUri
```
Get-GitHubEvent -Uri <String> [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Lists events for an issue, repository, or a single event.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubEvent -OwnerName microsoft -RepositoryName PowerShellForGitHub
```

Get the events for the microsoft\PowerShellForGitHub project.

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

### -EventId
The ID of a specific event to get.
If not supplied, will return back all events for this repository.

```yaml
Type: System.Int64
Parameter Sets: EventElements, EventUri
Aliases:

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Issue
Issue number to get events for.
If not supplied, will return back all events for this repository.

```yaml
Type: System.Int64
Parameter Sets: IssueElements, IssueUri
Aliases: IssueNumber

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OwnerName
Owner of the repository.
If not supplied here, the DefaultOwnerName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: RepositoryElements, EventElements, IssueElements
Aliases:

Required: True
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
Parameter Sets: RepositoryElements, EventElements, IssueElements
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
Parameter Sets: EventUri, IssueUri, RepositoryUri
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

### GitHub.Event
## NOTES

## RELATED LINKS

