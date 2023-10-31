### Local project file
`Pulumi.yaml` plus optional program code such as `__main__.py`

### Distinct 'Stacks' that can be managed from the same project file
`Pulumi.<env>.yaml`

### Select current stack to work with
`pulumi stack select <stack-name>`

### Which is the current stack?
`pulumi stack`

### Which stacks are defined for current project?
`pulumi stack ls`

### Create/update infrastructure defined by local project files and current stack
`pulumi up`

### Dry run `pulumi up`
`pulumi preview`

### Sync Pulumi state with providers' actual infrastructure
(In case the infrastructure has been changed from outside Pulumi, as in manual edits in Google Cloud.)  
`pulumi refresh`

### Convert basic/declarative yaml project file to a program
`pulumi convert --from yaml --language python`

