<!-- Generated -->
# New-GitHubIssue

## SYNOPSIS
Create a new Issue on GitHub.

## SYNTAX

### Elements (Default)
```
New-GitHubIssue [-OwnerName <String>] [-RepositoryName <String>] -Title <String> [-Body <String>]
 [-Assignee <String[]>] [-Milestone <Int64>] [-Label <String[]>] [-MediaType <String>] [-AccessToken <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Uri
```
New-GitHubIssue -Uri <String> -Title <String> [-Body <String>] [-Assignee <String[]>] [-Milestone <Int64>]
 [-Label <String[]>] [-MediaType <String>] [-AccessToken <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Create a new Issue on GitHub.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
New-GitHubIssue -OwnerName microsoft -RepositoryName PowerShellForGitHub -Title 'Test Issue'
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

### -Assignee
Login(s) for Users to assign to the issue.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Body
The contents of the issue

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
Label(s) to associate with this issue.

```yaml
Type: System.String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MediaType
The format in which the API will return the body of the issue.

Raw  - Return the raw markdown body.
       Response will include body.
       This is the default if you do not pass any specific media type.
Text - Return a text only representation of the markdown body.
       Response will include body_text.
Html - Return HTML rendered from the body's markdown.
       Response will include body_html.
Full - Return raw, text and HTML representations.
       Response will include body, body_text, and body_html.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: Raw
Accept pipeline input: False
Accept wildcard characters: False
```

### -Milestone
The number of the milestone to associate this issue with.

```yaml
Type: System.Int64
Parameter Sets: (All)
Aliases: MilestoneNumber

Required: False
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

### -Title
The title of the issue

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

### GitHub.Issue
## NOTES

## RELATED LINKS

