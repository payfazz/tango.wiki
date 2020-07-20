### cmd

This directory should have 3 sub directory which used to store `main.go` files for 3 types of service entry point:
1. `migrate` for running migration code inside `database/migration` directory into database
2. `generate-sql` for generating sql migration query from migration code inside `database/migration` directory
3. `tango` later will be changed to `project-name`

### config

This directory is used for storing configuration files which can be overriden using unix environment variables