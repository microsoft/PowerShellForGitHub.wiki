<!-- Generated -->
# Join-GitHubUri

## SYNOPSIS
Combines the provided repository elements into a repository URL.

## SYNTAX

```
Join-GitHubUri [-OwnerName] <String> [-RepositoryName] <String> [<CommonParameters>]
```

## DESCRIPTION
Combines the provided repository elements into a repository URL.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -OwnerName
Owner of the repository.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RepositoryName
Name of the repository.

```yaml
Type: System.String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

### [String] - The repository URL.
## NOTES

## RELATED LINKS

