<!-- Generated -->
# Move-GitHubProjectCard

## SYNOPSIS
Move a GitHub Project Card.

## SYNTAX

```
Move-GitHubProjectCard [-Card] <Int64> [-Top] [-Bottom] [[-After] <Int64>] [[-Column] <Int64>]
 [[-AccessToken] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Move a GitHub Project Card.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Move-GitHubProjectCard -Card 999999 -Top
```

Moves the project card with ID 999999 to the top of the column.

### EXAMPLE 2
```
Move-GitHubProjectCard -Card 999999 -Bottom
```

Moves the project card with ID 999999 to the bottom of the column.

### EXAMPLE 3
```
Move-GitHubProjectCard -Card 999999 -After 888888
```

Moves the project card with ID 999999 to the position after the card ID 888888.
Within the same column.

### EXAMPLE 4
```
Move-GitHubProjectCard -Card 999999 -After 888888 -Column 123456
```

Moves the project card with ID 999999 to the position after the card ID 888888, in
the column with ID 123456.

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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -After
Moves the card to the position after the card ID specified.

```yaml
Type: System.Int64
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -Bottom
Moves the card to the bottom of the column.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Card
ID of the card to move.

```yaml
Type: System.Int64
Parameter Sets: (All)
Aliases: CardId

Required: True
Position: 1
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Column
The ID of a column in the same project to move the card to.

```yaml
Type: System.Int64
Parameter Sets: (All)
Aliases: ColumnId

Required: False
Position: 3
Default value: 0
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Top
Moves the card to the top of the column.

```yaml
Type: System.Management.Automation.SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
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

### GitHub.ProjectCard
### GitHub.ProjectColumn
## OUTPUTS

## NOTES

## RELATED LINKS

