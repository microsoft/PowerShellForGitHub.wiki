<!-- Generated -->
# Get-GitHubProjectColumn

## SYNOPSIS
Get the columns for a given GitHub Project.

## SYNTAX

### Column (Default)
```
Get-GitHubProjectColumn -Column <Int64> [-AccessToken <String>] [<CommonParameters>]
```

### Project
```
Get-GitHubProjectColumn -Project <Int64> [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Get the columns for a given GitHub Project.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubProjectColumn -Project 999999
```

Get the columns for project 999999.

### EXAMPLE 2
```
Get-GitHubProjectColumn -Column 999999
```

Get the column with ID 999999.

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

### -Column
ID of the column to retrieve.

```yaml
Type: System.Int64
Parameter Sets: Column
Aliases: ColumnId

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName, ByValue)
Accept wildcard characters: False
```

### -Project
ID of the project to retrieve a list of columns for.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### GitHub.Project
### GitHub.ProjectCard
### GitHub.ProjectColumn
## OUTPUTS

### GitHub.ProjectColumn
## NOTES

## RELATED LINKS

