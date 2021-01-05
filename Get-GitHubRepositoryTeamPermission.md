<!-- Generated -->
# Get-GitHubRepositoryTeamPermission

## SYNOPSIS
Retrieve team permissions for a repository on GitHub.

## SYNTAX

### TeamNameElements (Default)
```
Get-GitHubRepositoryTeamPermission [-OwnerName <String>] [-RepositoryName <String>] -TeamName <String>
 [-AccessToken <String>] [<CommonParameters>]
```

### TeamSlugElements
```
Get-GitHubRepositoryTeamPermission [-OwnerName <String>] [-RepositoryName <String>] -TeamSlug <String>
 [-AccessToken <String>] [<CommonParameters>]
```

### TeamSlugUri
```
Get-GitHubRepositoryTeamPermission -Uri <String> -TeamSlug <String> [-AccessToken <String>]
 [<CommonParameters>]
```

### TeamNameUri
```
Get-GitHubRepositoryTeamPermission -Uri <String> -TeamName <String> [-AccessToken <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieve team permissions for a repository on GitHub.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubRepositoryTeamPermission -Uri https://github.com/microsoft/PowerShellForGitHub -TeamName Devs
```

Gets permission for the Devs team on the microsoft/PowerShellForGitHub repository.

### EXAMPLE 2
```
Get-GitHubRepositoryTeamPermission -OwnerName microsoft -RepositoryName PowerShellForGitHub -TeamName Admins
```

Gets permission for the Admin team on the microsoft/PowerShellForGitHub repository.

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
Parameter Sets: TeamNameElements, TeamSlugElements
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
Parameter Sets: TeamNameElements, TeamSlugElements
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TeamName
The name of the team.
Note: This will be slower than querying by TeamSlug since it requires retrieving
all teams first.

```yaml
Type: System.String
Parameter Sets: TeamNameElements, TeamNameUri
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TeamSlug
The slug (a unique key based on the team name) of the team.

```yaml
Type: System.String
Parameter Sets: TeamSlugElements, TeamSlugUri
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Uri
Uri for the repository.
The OwnerName and RepositoryName will be extracted from here instead of needing to provide
them individually.

```yaml
Type: System.String
Parameter Sets: TeamSlugUri, TeamNameUri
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
### GitHub.Organization
### GitHub.PullRequest
### GitHub.Project
### GitHub.ProjectCard
### GitHub.ProjectColumn
### GitHub.Reaction
### GitHub.Release
### GitHub.ReleaseAsset
### GitHub.Repository
### GitHub.Team
## OUTPUTS

### GitHub.RepositoryTeamPermission
## NOTES

## RELATED LINKS

