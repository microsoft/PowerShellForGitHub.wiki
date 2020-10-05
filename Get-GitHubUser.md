<!-- Generated -->
# Get-GitHubUser

## SYNOPSIS
Retrieves information about the specified user on GitHub.

## SYNTAX

### ListAndSearch (Default)
```
Get-GitHubUser [-UserName <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Current
```
Get-GitHubUser [-Current] [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Retrieves information about the specified user on GitHub.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubUser -UserName octocat
```

Gets information on just the user named 'octocat'

### EXAMPLE 2
```
'octocat', 'PowerShellForGitHubTeam' | Get-GitHubUser
```

Gets information on the users named 'octocat' and 'PowerShellForGitHubTeam'

### EXAMPLE 3
```
Get-GitHubUser
```

Gets information on every GitHub user.

### EXAMPLE 4
```
Get-GitHubUser -Current
```

Gets information on the current authenticated user.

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

### -Current
If specified, gets information on the current user.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: Current
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserName
The GitHub user to retrieve information for.
If not specified, will retrieve information on all GitHub users
(and may take a while to complete).

```yaml
Type: System.String
Parameter Sets: ListAndSearch
Aliases: User, Name

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### GitHub.User
## OUTPUTS

### GitHub.User
## NOTES
The email key in the following response is the publicly visible email address from the
user's GitHub profile page. 
You only see publicly visible email addresses when
authenticated with GitHub.

When setting up your profile, a user can select a primary email address to be public
which provides an email entry for this endpoint. 
If the user does not set a public
email address for email, then it will have a value of null.

## RELATED LINKS

