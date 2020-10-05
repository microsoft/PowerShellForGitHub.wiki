<!-- Generated -->
# Get-GitHubOrganizationMember

## SYNOPSIS
Retrieve list of members within an organization.

## SYNTAX

```
Get-GitHubOrganizationMember [-OrganizationName] <String> [[-AccessToken] <String>] [<CommonParameters>]
```

## DESCRIPTION
Retrieve list of members within an organization.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubOrganizationMember -OrganizationName PowerShell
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OrganizationName
The name of the organization

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### [String]
## OUTPUTS

### GitHub.User
### List of members within the organization.
## NOTES

## RELATED LINKS

