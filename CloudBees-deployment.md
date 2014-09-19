# Deployment
`bees app:create gazpachoquest.rest`

`bees db:create gazpachoquest -u gazpachoquest -p mypassword gazpachoquest`

`bees app:bind -db gazpachoquest -a gazpachoquest.rest -as gazpachoquest`

# Undeployment

    bees db:delete gazpachoquest
    bees app:delete gazpachoquest.rest
    