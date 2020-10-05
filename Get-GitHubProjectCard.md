<!-- Generated -->
# Get-GitHubProjectCard

## SYNOPSIS
Get the cards for a given GitHub Project Column.

## SYNTAX

### Card (Default)
```
Get-GitHubProjectCard -Card <Int64> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

### Column
```
Get-GitHubProjectCard -Column <Int64> [-State <String>] [-AccessToken <String>] [<CommonParameters>]
```

## DESCRIPTION
Get the cards for a given GitHub Project Column.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Get-GitHubProjectCard -Column 999999
```

Get the the not_archived cards for column 999999.

### EXAMPLE 2
```
Get-GitHubProjectCard -Column 999999 -State All
```

Gets all the cards for column 999999, no matter the State.

### EXAMPLE 3
```
Get-GitHubProjectCard -Column 999999 -State Archived
```

Gets the archived cards for column 999999.

### EXAMPLE 4
```
Get-GitHubProjectCard -Card 999999
```

Gets the card with ID 999999.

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

### -Card
{{ Fill Card Description }}

```yaml
Type: System.Int64
Parameter Sets: Card
Aliases: CardId

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Column
ID of the column to retrieve cards for.

```yaml
Type: System.Int64
Parameter Sets: Column
Aliases: ColumnId

Required: True
Position: Named
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -State
Only cards with this State are returned.
Options are all, archived, or NotArchived (default).

```yaml
Type: System.String
Parameter Sets: (All)
Aliases: ArchivedState

Required: False
Position: Named
Default value: NotArchived
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### GitHub.ProjectCard
### GitHub.ProjectColumn
## OUTPUTS

### GitHub.ProjectCard
## NOTES

## RELATED LINKS

