# The contract
Plugin interfaces with CLI through the following functions:
* Run(cliConnection CliConnection, args []string)
* GetMetadata() PluginMetadata

* CliConnection interface
    * CliCommandWithoutTerminalOutput(args ...string) ([]string, error)
    * CliCommand(args ...string) ([]string, error)

* PluginMetadata interface
    * Name         string
    * Alias        string
    * HelpText     string
    * UsageDetails Usage