<!-- Generated -->
# Remove-GitHubProjectCard

## SYNOPSIS
Removes a project card.

## SYNTAX

```
Remove-GitHubProjectCard [-Card] <Int64> [-Force] [[-AccessToken] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Removes a project card.

The Git repo for this module can be found here: http://aka.ms/PowerShellForGitHub

## EXAMPLES

### EXAMPLE 1
```
Remove-GitHubProjectCard -Card 999999
```

Remove project card with ID 999999.

### EXAMPLE 2
```
Remove-GitHubProjectCard -Card 999999 -Confirm:$False
```

Remove project card with ID 999999 without prompting for confirmation.

### EXAMPLE 3
```
Remove-GitHubProjectCard -Card 999999 -Force
```

Remove project card with ID 999999 without prompting for confirmation.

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

### -Card
ID of the card to remove.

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

### -Force
If this switch is specified, you will not be prompted for confirmation of command execution.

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
## OUTPUTS

## NOTES

## RELATED LINKS

