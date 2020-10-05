<!-- Generated -->
# Get-GitHubRepository

## SYNOPSIS
Retrieves information about a repository or list of repositories on GitHub.

## SYNTAX

### AuthenticatedUser (Default)
```
Get-GitHubRepository [-Visibility <String>] [-Affiliation <String[]>] [-Type <String>] [-Sort <String>]
 [-Direction <String>] [-AccessToken <String>] [<CommonParameters>]
```

### ElementsOrUser
```
Get-GitHubRepository [-OwnerName <String>] [-RepositoryName <String>] [-Type <String>] [-Sort <String>]
 [-Direction <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Uri
```
Get-GitHubRepository -Uri <String> [-AccessToken <String>] [<CommonParameters>]
```

### Organization
```
Get-GitHubRepository [-OrganizationName <String>] [-Type <String>] [-Sort <String>] [-Direction <String>]
 [-AccessToken <String>] [<CommonParameters>]
```

### PublicRepos
```
Get-GitHubRepository [-GetAllPublicRepositories] [-Since <Int64>] [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves information about a repository or list of repositories on GitHub.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubRepository
```

Gets all repositories for the current authenticated user.

### EXAMPLE 2
```
Get-GitHubRepository -GetAllPublicRepositories
```

Gets all public repositories on GitHub.

### EXAMPLE 3
```
Get-GitHubRepository -OwnerName octocat
```

Gets all of the repositories for the user octocat

### EXAMPLE 4
```
Get-GitHubUser -UserName octocat | Get-GitHubRepository
```

Gets all of the repositories for the user octocat

### EXAMPLE 5
```
Get-GitHubRepository -Uri https://github.com/microsoft/PowerShellForGitHub
```

Gets information about the microsoft/PowerShellForGitHub repository.

### EXAMPLE 6
```
$repo | Get-GitHubRepository
```

You can pipe in a previous repository to get its refreshed information.

### EXAMPLE 7
```
Get-GitHubRepository -OrganizationName PowerShell
```

Gets all of the repositories in the PowerShell organization.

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

### -Affiliation
Can be one or more of:

owner - Repositories that are owned by the authenticated user

collaborator - Repositories that the user has been added to as a collaborator

organization_member - Repositories that the user has access to through being
a member of an organization. 
This includes every repository on every team that the user
is on.

```yaml
Type: System.String[]
Parameter Sets: AuthenticatedUser
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Direction
Direction of the sort that is to be applied to the results.

```yaml
Type: System.String
Parameter Sets: AuthenticatedUser, ElementsOrUser, Organization
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GetAllPublicRepositories
If this is specified with no other parameter, then instead of returning back all
repositories for the current authenticated user, it will instead return back all
public repositories on GitHub in the order in which they were created.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: PublicRepos
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -OrganizationName
The name of the organization to retrieve the repositories for.

```yaml
Type: System.String
Parameter Sets: Organization
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -OwnerName
Owner of the repository.
If not supplied here, the DefaultOwnerName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: ElementsOrUser
Aliases: UserName

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -RepositoryName
Name of the repository.
If not supplied here, the DefaultRepositoryName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: ElementsOrUser
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Since
The ID of the last public repository that you have seen. 
If specified with
-GetAllPublicRepositories, will only return back public repositories created _after_ this
one.

```yaml
Type: System.Int64
Parameter Sets: PublicRepos
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sort
Property that the results should be sorted by

```yaml
Type: System.String
Parameter Sets: AuthenticatedUser, ElementsOrUser, Organization
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Type
The type of repository to return.

```yaml
Type: System.String
Parameter Sets: AuthenticatedUser, ElementsOrUser, Organization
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

### -Visibility
The type of visibility/accessibility for the repositories to return.

```yaml
Type: System.String
Parameter Sets: AuthenticatedUser
Aliases:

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

### GitHub.Repository
## NOTES

## RELATED LINKS

