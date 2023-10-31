### Local project file
`Pulumi.yaml` plus optional program code such as `__main__.py`

### Distinct 'Stacks' that can be managed from the same project file
`Pulumi.<env>.yaml`

### Select current stack to work with
`pulumi stack select <stack-name>`

### Create/update infrastructure defined by local project files and current stack
`pulumi up`

### Dry run `pulumi up`
`pulumi preview`

### Convert basic/declarative yaml project file to a program
`pulumi convert --from yaml --language python`

