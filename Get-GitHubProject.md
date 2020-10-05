<!-- Generated -->
# Get-GitHubProject

## SYNOPSIS
Get the projects for a given GitHub user, repository or organization.

## SYNTAX

### Elements (Default)
```
Get-GitHubProject -OwnerName <String> -RepositoryName <String> [-State <String>] [-AccessToken <String>]
 [<CommonParameters>]
```

### ProjectObject
```
Get-GitHubProject -Uri <String> -Project <Int64> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Uri
```
Get-GitHubProject -Uri <String> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Organization
```
Get-GitHubProject -OrganizationName <String> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

### User
```
Get-GitHubProject -UserName <String> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Project
```
Get-GitHubProject -Project <Int64> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Get the projects for a given GitHub user, repository or organization.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubProject -OwnerName microsoft -RepositoryName PowerShellForGitHub
```

Get the projects for the microsoft\PowerShellForGitHub repository.

### EXAMPLE 2
```
Get-GitHubProject -OrganizationName Microsoft
```

Get the projects for the Microsoft organization.

### EXAMPLE 3
```
Get-GitHubProject -Uri https://github.com/Microsoft/PowerShellForGitHub
```

Get the projects for the microsoft\PowerShellForGitHub repository using the Uri.

### EXAMPLE 4
```
Get-GitHubProject -UserName GitHubUser
```

Get the projects for the user GitHubUser.

### EXAMPLE 5
```
Get-GitHubProject -OwnerName microsoft -RepositoryName PowerShellForGitHub -State Closed
```

Get closed projects from the microsoft\PowerShellForGitHub repo.

### EXAMPLE 6
```
Get-GitHubProject -Project 4378613
```

Get a project by id, with this parameter you don't need any other information.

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

### -OrganizationName
The name of the organization to get projects for.

```yaml
Type: System.String
Parameter Sets: Organization
Aliases:

Required: True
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

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Project
ID of the project to retrieve.

```yaml
Type: System.Int64
Parameter Sets: ProjectObject
Aliases: ProjectId

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

```yaml
Type: System.Int64
Parameter Sets: Project
Aliases: ProjectId

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RepositoryName
Name of the repository.
If not supplied here, the DefaultRepositoryName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: Elements
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -State
Only projects with this state are returned.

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

### -Uri
Uri for the repository.
The OwnerName and RepositoryName will be extracted from here instead of needing to provide
them individually.

```yaml
Type: System.String
Parameter Sets: ProjectObject, Uri
Aliases: RepositoryUrl

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -UserName
The name of the user to get projects for.

```yaml
Type: System.String
Parameter Sets: User
Aliases:

Required: True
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

### GitHub.Project
## NOTES

## RELATED LINKS

