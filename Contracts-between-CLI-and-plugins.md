# The contract
###Plugin must implement these 2 functions:
* Run(cliConnection CliConnection, args []string)
* GetMetadata() PluginMetadata

###Plugin can interact with CLI with the following interfaces
* CliConnection interface
    * CliCommandWithoutTerminalOutput(args ...string) ([]string, error)
    * CliCommand(args ...string) ([]string, error)

* PluginMetadata struct{}
    * Name     string
    * Version  VersionType
    * Commands []Command

* Version struct{}
    * Major int
    * Minor int
    * Build int

* Command struct{}
    * Name         string
    * Alias        string
    * HelpText     string
    * UsageDetails Usage

* Usage struct{}
    * Usage   string
    * Options map[string]string
