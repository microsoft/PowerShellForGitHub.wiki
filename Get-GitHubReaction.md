<!-- Generated -->
# Get-GitHubReaction

## SYNOPSIS
Retrieve reactions of a given GitHub Issue or Pull Request.

## SYNTAX

### ElementsIssue (Default)
```
Get-GitHubReaction -OwnerName <String> -RepositoryName <String> -Issue <Int64> [-ReactionType <String>]
 [-AccessToken <String>] [<CommonParameters>]
```

### ElementsPullRequest
```
Get-GitHubReaction -OwnerName <String> -RepositoryName <String> -PullRequest <Int64> [-ReactionType <String>]
 [-AccessToken <String>] [<CommonParameters>]
```

### UriPullRequest
```
Get-GitHubReaction -Uri <String> -PullRequest <Int64> [-ReactionType <String>] [-AccessToken <String>]
 [<CommonParameters>]
```

### UriIssue
```
Get-GitHubReaction -Uri <String> -Issue <Int64> [-ReactionType <String>] [-AccessToken <String>]
 [<CommonParameters>]
```

## DESCRIPTION
Retrieve reactions of a given GitHub Issue or Pull Request.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubReaction -OwnerName Microsoft -RepositoryName PowerShellForGitHub -Issue 157
```

Gets the reactions for issue 157 from the Microsoft\PowerShellForGitHub
project.

### EXAMPLE 2
```
Get-GitHubReaction -OwnerName Microsoft -RepositoryName PowerShellForGitHub -Issue 157 -ReactionType eyes
```

Gets the 'eyes' reactions for issue 157 from the Microsoft\PowerShellForGitHub
project.

### EXAMPLE 3
```
Get-GitHubIssue -OwnerName Microsoft -RepositoryName PowerShellForGitHub -Issue 157 | Get-GitHubReaction
```

Gets a GitHub issue and pipe it into Get-GitHubReaction to get all
the reactions for that issue.

### EXAMPLE 4
```
Get-GitHubPullRequest -Uri https://github.com/microsoft/PowerShellForGitHub -PullRequest 193 | Get-GitHubReaction
```

Gets a GitHub pull request and pipes it into Get-GitHubReaction
to get all the reactions for that pull request.

## PARAMETERS

### -AccessToken
If provided, this will be used as the AccessToken for authentication with the
REST Api.
Otherwise, will attempt to use the configured value or will run
unauthenticated.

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
The issue number.

```yaml
Type: System.Int64
Parameter Sets: ElementsIssue, UriIssue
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
Parameter Sets: ElementsIssue, ElementsPullRequest
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PullRequest
The pull request number.

```yaml
Type: System.Int64
Parameter Sets: ElementsPullRequest, UriPullRequest
Aliases: PullRequestNumber

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ReactionType
The type of reaction you want to retrieve.
This is also called the 'content' in
the GitHub API.
Valid options are based off:
https://developer.github.com/v3/reactions/#reaction-types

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

### -RepositoryName
Name of the repository.
If not supplied here, the DefaultRepositoryName configuration property value will be used.

```yaml
Type: System.String
Parameter Sets: ElementsIssue, ElementsPullRequest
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
Parameter Sets: UriPullRequest, UriIssue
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
### GitHub.Repository
## OUTPUTS

### GitHub.Reaction
## NOTES
Currently, issue comments, pull request comments and commit comments are not supported.

## RELATED LINKS

