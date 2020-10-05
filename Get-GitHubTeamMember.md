<!-- Generated -->
# Get-GitHubTeamMember

## SYNOPSIS
Retrieve list of team members within an organization.

## SYNTAX

### Slug (Default)
```
Get-GitHubTeamMember -OrganizationName <String> -TeamSlug <String> [-AccessToken <String>] [<CommonParameters>]
```

### Name
```
Get-GitHubTeamMember -OrganizationName <String> -TeamName <String> [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Retrieve list of team members within an organization.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
$members = Get-GitHubTeamMember -Organization PowerShell -TeamName Everybody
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

### -OrganizationName
The name of the organization.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TeamName
The name of the team in the organization.

```yaml
Type: System.String
Parameter Sets: Name
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -TeamSlug
The slug (a unique key based on the team name) of the team in the organization.

```yaml
Type: System.String
Parameter Sets: Slug
Aliases:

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
### GitHub.Release
### GitHub.ReleaseAsset
### GitHub.Repository
### GitHub.Team
## OUTPUTS

### GitHub.User
## NOTES

## RELATED LINKS

